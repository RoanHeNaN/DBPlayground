# DBPlayground

DBPlayground 是一个 C++17 数据库内核实验项目，起步于 CMU 15-445。当前的重点是存算分离场景下的表读写，包括如何在对象存储上顺序追加日志、让新数据及时可查，以及如何将日志整理成列式文件。

项目提供 C++ 库、一个本地 KV 示例和一组 GoogleTest 测试。想了解云表协议，可以直接运行 [CloudPathTest](test/Cloud/CloudPathTest.cpp)，无需启动 MinIO。

## 快速开始

在 macOS 或 Linux 上准备 Git、CMake 3.20+、支持 C++17 的编译器，以及 libcurl 和 OpenSSL 的开发库。默认构建包含 S3 客户端，即使只运行内存测试也需要这两个库。Boost、fmt、glog、GoogleTest 和 zlib-ng 通过 Git 子模块引入。

```bash
git clone https://github.com/RoanHeNaN/DBPlayground.git
cd DBPlayground
git submodule update --init --recursive
cmake -S . -B build -DDBPLAYGROUND_BUILD_TESTS=ON

# 运行内存中的云表导入、快照查询和 WAL 索引测试
cmake --build build --target CloudPathTest -j

# 构建并运行本地 KV 示例
cmake --build build --target dbplayground -j
./build/dbplayground
```

[示例程序](main.cpp) 写入 0 到 99 的整数键，逐个读回并打印对应的值。预期输出从 `0 : 100` 到 `99 : 199`。

## 云表如何读写

[CloudTable](src/Cloud/CloudTable.h) 为每张表创建写入器、索引器和查询快照。文件内容通过 `IStorage` 读写，表状态通过 `IMetadataStore` 的条件写入更新。测试可以使用内存实现，也可以接入 S3 兼容的对象存储。

```text
CloudTableWriter ──► 顺序 WAL ──► CloudWalIndexer ──► 列式数据文件
                        │                                │
                        │ 可见但尚未索引的日志             │ 已索引的数据
                        └───────────► 查询快照 ◄──────────┘
                                        │
                                 CloudTableSource
                                        │
                                  ScanExecutor
```

1. **写入**。调用 `NewWriter()` 和 `Start()` 取得写入权，再通过 `Import()` 追加批次。新写入器接管表后，旧写入器会失去写入权。调用方须串行调用同一个写入器。
2. **查询**。`OpenSnapshot()` 创建不可变的读取视图。查询按清单（manifest）读取列式文件，再读取尚未进入这些文件的可见 WAL。后续导入不会改变已打开的快照。
3. **建立索引**。调用 `NewIndexer()` 创建索引器。每次 `Index()` 从上次索引位置继续处理连续的 WAL，将追加的数据写成列式文件，更新清单、批次索引和表状态。

### 写入后何时可见

`CloudImportBatch::visibility` 控制写入时是否立即发布。读者可以选择是否探测尚未发布的连续 WAL。

| 写入模式 | 只读已发布数据的 `OpenSnapshot(false)` | 默认的 `OpenSnapshot()` |
| --- | --- | --- |
| `Immediate`（默认） | 成功发布后即可读，无需等待索引 | 同样可读 |
| `Deferred` | 等待索引器或后续立即写入发布这段日志 | 可提前读到探测窗口内的连续日志 |

例如，先延迟写入批次 A，再立即写入批次 B。B 成功发布时，发布进度也覆盖了 A。此时新打开的 `OpenSnapshot(false)` 能读到两个批次，即使它们都还没有转成列式文件。

## 本地存储与查询

| 模块 | 当前能力 |
| --- | --- |
| [MiniKV](src/Core/MiniKV.h) | B+Tree 通过保序键定位 RID，TupleStore 保存值。支持插入、查找、删除和关闭后重新打开 |
| [表读取](src/Table) | `RowTableSource` 将 KV 行记录解码为列式批次，`TableSource` 组合文件格式与存储后端，两者都实现 `ITableSource` |
| [列式文件](src/Table/Format) | 自研 DBC1 格式支持 Plain 编码、无压缩或 Zlib 压缩、按列投影和范围读取。未压缩的定长列可以按偏移直接读取 |
| [扫描执行](src/Execution) | `ScanExecutor` 通过统一接口按批读取 `Chunk`，支持选择列和调整列顺序 |
| [IO 实验](src/Io) | 基于 poll 的单线程 Reactor，尚未接入存储调度或网络服务 |

### MiniKV 示例

`MiniKV` 的 key/value 在存储层都是字节串，类型由调用方负责编码：

```cpp
#include <cstdint>
#include <iostream>
#include <string>

#include "Common/Codec.h"
#include "Core/MiniKV.h"

int main() {
  dbplay::MiniKV db("example.db", dbplay::Type::Int64, dbplay::Type::Int32);

  const auto key = dbplay::encode_key<int64_t>(42);
  const auto value = dbplay::encode_value<int32_t>(100);

  if (!db.Insert(key, value)) {
    return 1;  // 当前 Insert 不覆盖已经存在的 key
  }

  std::string raw;
  if (db.Get(key, &raw)) {
    std::cout << dbplay::decode_value<int32_t>(dbplay::Slice(raw)) << "\n";
  }

  db.Close();  // 析构时也会幂等地 flush
}
```

当前 `DiskManager` 的数据库路径需要带文件扩展名，例如 `example.db`。

## 测试与开发

项目使用自定义 CMake 目标直接运行 GoogleTest。每个 `test/<模块>/<名称>Test.cpp` 都对应一个同名的构建并运行目标。新增测试文件后需重新执行 CMake 配置。

```bash
cmake --build build --target test -j         # 构建并运行全部测试
cmake --build build --target build-tests -j  # 只构建测试
cmake --build build --target ScanExecutorTest
```

### MinIO 集成测试

未设置 `MINIO_ENDPOINT` 时，S3 测试自动跳过。要验证真实对象存储上的行为，请先创建专用测试桶，设置 `MINIO_ENDPOINT`、`MINIO_ACCESS_KEY`、`MINIO_SECRET_KEY` 和 `MINIO_BUCKET`。具体配置见[云端测试指南](docs/CloudTesting.md)。

```bash
cmake --build build --target S3ClientSmokeTest  # 签名、条件写入和范围读取
cmake --build build --target S3AdaptersTest     # 文件和元数据适配器
cmake --build build --target S3IntegrationTest  # 导入、查询、索引和写入权切换
```

核心库目标为 `dbplayground_lib`。配置时可用 `-DDBPLAYGROUND_BUILD_SHARED=OFF` 构建静态库，或用 `-DDBPLAYGROUND_BUILD_TESTS=OFF` 关闭测试目标。安装 clang-format 后，运行 `cmake --build build --target format` 可原地格式化 `src/` 和 `test/`。

## 当前边界与设计文档

- **云表**。当前实现聚焦追加写入、快照读取和顺序 WAL 索引。完整事务恢复、自动合并和对象回收仍待完善。参见[云表分层](docs/design/CloudTableLayering.md)、[WAL 并发控制](docs/design/WAL并发控制设计.md)和[对象存储垃圾回收](docs/design/CloudGarbageCollection.md)。
- **存储**。MiniKV 支持定长排序键，String 和 Blob 可用作值。DBC1 每个文件包含一个 row group，每列一个 page。参见[存储引擎](docs/design/StorageEngineRefactor.md)、[列式文件格式](docs/design/NativeColumnarFileFormat.md)和[列式读取路径](docs/design/ColumnarReadPath.md)。
- **查询**。目前以扫描和投影为主。表达式求值、过滤下推、SQL 解析、优化器和服务端协议尚未实现。参见[表读取接口](docs/design/ColumnarTableSource.md)和[表达式引擎设计](docs/design/ExpressionEngine.md)。
