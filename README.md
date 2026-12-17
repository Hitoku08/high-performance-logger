# High-Performance Logger

[English](#english) | [中文](#中文)

<a id="english"></a>

A C++17 logging library with two output modes:

- **Console logging** with `fmt`-style macros: `EXT_LOG_INFO("user={} cost={}ms", name, ms)`
- **High-performance file logging**: each log is serialized with protobuf, compressed with zstd, encrypted with ECDH + AES, buffered in a memory-mapped file and written to disk by a background thread. An offline `decoder` tool turns the log files back into readable text.

## Features

- **fmt-style formatting.** Arguments are formatted only when the level is enabled. A stack buffer avoids heap allocation for short messages.
- **Compile-time filtering.** Define `LOGGER_ACTIVE_LEVEL` to remove lower-level log calls entirely; their arguments are not even evaluated.
- **Runtime filtering.** `SetLevel()` changes the level at any time and is thread-safe.
- **Pluggable sinks and formatters.** One handle can write to several sinks, and each sink can use its own formatter.
- **Small log files.** Logs are stored as protobuf binary and compressed with streaming zstd. Logs in the same chunk share one compression context, so repeated text compresses very well.
- **Encrypted logs.** Each process generates its own key pair and derives an AES key from the server public key using ECDH (secp256r1). Only the holder of the server private key can read the logs.
- **No log loss on crash.** Logs go into a memory-mapped file first. If the process crashes, the data is still in the mapping file and is written to the log file the next time the sink starts.
- **Non-blocking disk writes.** Two mmap buffers (master/slave) are used. The caller writes into master; when it is 80% full the two are swapped and a background thread writes slave to disk.
- **File rotation and cleanup.** A new file is started when the current one exceeds `single_size`. A timer deletes the oldest files when the total size exceeds `total_size`.
- **Safe decoding.** A wrong key or a corrupted or truncated file produces a clear error instead of garbage output.

## Architecture

```
EXT_LOG_INFO("x={}", x)            compile-time level filter
        │
VariadicLogHandle                  runtime level check, then fmt formatting
        │
LogHandle                          dispatches to every sink
        │
        ├── ConsoleSink ── DefaultFormatter ── stdout
        │
        └── EffectiveSink
              EffectiveFormatter (protobuf)
                → zstd stream compression
                → AES encryption
                → [ItemHeader | data] appended to master mmap
                      │  master > 80% full, or Flush()
                      ▼
                swap master / slave
                      │  background thread
                      ▼
                [ChunkHeader | items...] appended to {prefix}_{YYYYmmddHHMMSS}.log

decoder:  log file → ECDH key per chunk → AES decrypt → zstd decompress → protobuf → text
```

## Requirements

| Item | Version |
|---|---|
| OS | Windows 10/11, x64 |
| Compiler | Visual Studio 2022 (MSVC v143), C++17 |
| CMake | 3.20 or later |
| Python | 3.x (runs the build script) |

All third-party libraries are included in `logger/third_party/`, so nothing else needs to be installed.

> **Linux:** the Linux build script and CMake branch exist, but the Linux implementations of the system utilities and mmap (`sys_util_linux.cc`, `mmap_linux.cc`) are not written yet.

## Build and Test

```powershell
python script/build_windows.py                    # build (Debug)
python script/build_windows.py --test             # build and run all unit tests
python script/build_windows.py --clean --test     # clean rebuild, then test
python script/build_windows.py --config Release   # Release build
```

The first build compiles protobuf and cryptopp and takes several minutes. Later builds are incremental.

Build outputs are in `build/x64-Debug/`:

| Program | Path |
|---|---|
| Examples | `build/x64-Debug/example/Debug/*.exe` |
| Decoder | `build/x64-Debug/decode/Debug/decoder.exe` |
| Unit tests | `build/x64-Debug/tests/Debug/*_test.exe` |

To run only some tests (after a build with `--test`):

```powershell
cd build/x64-Debug
ctest -C Debug -R Decoder --output-on-failure
```

## Usage

### 1. Console logging with macros

```cpp
#include "logger/logger.h"
#include "logger/sinks/console_sink.h"

int main() {
    auto sink = std::make_shared<logger::ConsoleSink>();
    auto handle = std::make_shared<logger::VariadicLogHandle>(sink);
    EXT_LOGGER_INIT(handle);                       // set the global handle

    EXT_LOG_DEBUG("hidden: default level is Info");
    EXT_LOG_INFO("hello {}", "logger");
    EXT_LOG_ERROR("open {} failed, code={}", "config.json", -1);

    handle->SetLevel(logger::LogLevel::kDebug);    // change level at runtime
    EXT_LOG_DEBUG("now visible");

    LOG_LOGGER_INFO(handle, "log through a specific handle");
}
```

Output:

```
[2026-01-01 12:00:00] [I] [main.cc:9] [1234:5678] hello logger
```

Available macros: `EXT_LOG_TRACE`, `EXT_LOG_DEBUG`, `EXT_LOG_INFO`, `EXT_LOG_WARN`, `EXT_LOG_ERROR`, `EXT_LOG_CRITICAL`. Each has a `LOG_LOGGER_xxx(handle, ...)` version for a specific handle. If `EXT_LOGGER_INIT` has not been called, the macros do nothing.

**Compile-time filtering:** define the level before including `logger.h` (or pass it as a compiler definition):

```cpp
#define LOGGER_ACTIVE_LEVEL LOGGER_LEVEL_INFO   // TRACE and DEBUG calls are compiled out
#include "logger/logger.h"
```

### 2. Encrypted, compressed file logging

```cpp
#include "logger/logger.h"
#include "logger/sinks/effective_sink.h"

int main() {
    logger::EffectiveSink::Conf conf;
    conf.dir = "logs";                 // output directory
    conf.prefix = "app";               // file name: app_20260101120000.log
    conf.pub_key = "04827405...";      // server public key, hex (65-byte uncompressed point)
    conf.single_size = logger::megabytes{4};     // start a new file above this size
    conf.total_size = logger::megabytes{100};    // delete oldest files above this total
    conf.interval = std::chrono::minutes{5};     // how often to check total size

    auto sink = std::make_shared<logger::EffectiveSink>(conf);
    auto handle = std::make_shared<logger::VariadicLogHandle>(sink);
    EXT_LOGGER_INIT(handle);

    EXT_LOG_INFO("order {} paid, amount={}", 10086, 99.5);
    sink->Flush();                     // optional: also called by the destructor
}
```

Notes:

- The client needs only the **server public key**. Keep the private key on the server; it is used only for decoding.
- One directory can be used by only one `EffectiveSink` at a time, because the cache files (`master_cache`, `slave_cache`) have fixed names.
- An invalid public key makes the constructor throw `std::invalid_argument`.
- To generate a key pair, use `logger::crypt::GenECDHKey()` and `logger::crypt::BinaryKeyToHex()` (see `example/crypt_example.cc`).

### 3. Decoding log files

```
decoder <log_file> <server_private_key_hex> <output_file> [pattern]
```

Example:

```powershell
.\build\x64-Debug\example\Debug\logger_example.exe
.\build\x64-Debug\decode\Debug\decoder.exe `
    (Get-ChildItem logger_example_put\*.log)[0].FullName `
    FAA5BBE9017C96BF641D19D0144661885E831B5DDF52539EF1AB4790C05E665E `
    out.txt
```

```
Decoded 100000 logs in 6 chunks -> out.txt
```

The default pattern is `[%l][%D:%S][%p:%t][%F:%f:%#]%v`, which gives:

```
[I][2026-01-01 12:00:00:257][16672:12304][logger_example.cc:main:48]hello
```

| Placeholder | Meaning |
|---|---|
| `%l` | level letter: T D I W E F |
| `%D` | local date and time, `2026-01-01 12:00:00` |
| `%S` | millisecond part, `000`–`999` |
| `%M` | full Unix timestamp in milliseconds |
| `%p` / `%t` | process ID / thread ID |
| `%F` / `%f` / `%#` | file name / function name / line number |
| `%v` | log message |
| `%%` | a literal `%` |

If the key is wrong or the file is damaged, the decoder prints an error with the file offset, deletes the output file and exits with code 1.

### 4. Custom formatter or sink

```cpp
class JsonFormatter : public logger::Formatter {
public:
    void Format(const logger::LogMsg& msg, logger::MemoryBuf* dest) override {
        dest->assign("{\"msg\":\"");
        dest->append(msg.message);
        dest->append("\"}\n");
    }
};

sink->SetFormatter(std::make_unique<JsonFormatter>());
```

To write logs somewhere else, inherit `logger::LogSink` and implement `Log`, `SetFormatter` and `Flush`.

## Log File Format

```
log file : [ ChunkHeader | ItemHeader | data | ItemHeader | data | ... ][ ChunkHeader | ... ] ...

ChunkHeader (144 bytes): magic 0xdeadbeefdada1100 (8) | size (8) | client public key (128, first 65 used)
ItemHeader  (8 bytes)  : magic 0xbe5fba11 (4) | size (4)
data                   : AES( zstd( protobuf EffectiveMsg ) )
```

- Each chunk is an independent zstd stream, so a chunk can be decoded without the chunks before it.
- Each chunk carries the public key of the process that wrote it, so logs from different processes can be in one file.
- `EffectiveMsg` fields: level, timestamp (ms), pid, tid, line, file_name, func_name, log_info. See `logger/proto/effective_msg.proto`.

## Project Layout

```
logger/
├── logger.h                 public macros (include this)
├── log_handle.h             LogHandle: level filter + sink dispatch
├── log_variadic_handle.h    VariadicLogHandle: fmt formatting
├── sinks/                   ConsoleSink, EffectiveSink
├── formatter/               DefaultFormatter, EffectiveFormatter
├── compress/                zstd / zlib stream compression
├── crypt/                   ECDH key exchange, AES
├── mmap/                    memory-mapped cache
├── context/                 thread pool, task runners, timers
├── utils/                   page size, pid/tid, local time, file size
├── proto/                   effective_msg.proto
└── third_party/             zstd, zlib, protobuf, cryptopp, fmt, googletest
decode/                      decoder tool and DecodeFormatter
example/                     runnable examples
tests/                       GoogleTest unit tests, one program per *_test.cc
script/                      build scripts and protoc
```

## Third-Party Libraries

| Library | Version | Use |
|---|---|---|
| zstd | 1.5.6 | compression |
| zlib | 1.2.13 | compression (alternative) |
| protobuf | 21.8 | binary log format |
| cryptopp | 8.9.0 | ECDH, AES |
| fmt | 11.0.2 | formatting (header-only) |
| googletest | 1.15.2 | unit tests |

---

<a id="中文"></a>

# 高性能日志库

一个 C++17 日志库，提供两种输出方式：

- **控制台日志**：使用 `fmt` 风格的宏，例如 `EXT_LOG_INFO("user={} cost={}ms", name, ms)`
- **高性能文件日志**：每条日志先用 protobuf 序列化，再用 zstd 压缩、ECDH + AES 加密，写入内存映射（mmap）缓存，由后台线程写入磁盘。离线工具 `decoder` 可以把日志文件还原成可读文本。

## 功能特点

- **fmt 风格格式化**：只有级别开启时才格式化参数；短消息使用栈上缓冲区，不分配堆内存。
- **编译期过滤**：定义 `LOGGER_ACTIVE_LEVEL` 后，低于该级别的日志调用会被完全去掉，参数也不会被求值。
- **运行时过滤**：`SetLevel()` 可以随时修改级别，线程安全。
- **可替换的 Sink 和 Formatter**：一个 handle 可以同时输出到多个 sink，每个 sink 可以使用自己的 formatter。
- **日志文件小**：日志以 protobuf 二进制存储，并使用 zstd 流式压缩。同一个 chunk 内的日志共享压缩上下文，重复内容压缩率很高。
- **日志加密**：每个进程生成自己的密钥对，用服务端公钥通过 ECDH（secp256r1）算出 AES 密钥。只有持有服务端私钥的人才能读取日志。
- **进程崩溃不丢日志**：日志先写入内存映射文件。进程崩溃后数据仍在映射文件中，下次启动 sink 时会补写到日志文件。
- **写磁盘不阻塞调用方**：使用 master/slave 两块 mmap 缓存。调用方写 master，写到 80% 时两者交换，由后台线程把 slave 写入磁盘。
- **文件切分与清理**：当前文件超过 `single_size` 时新建文件；定时任务在总大小超过 `total_size` 时删除最旧的文件。
- **安全解码**：私钥错误、文件损坏或被截断时给出明确的错误信息，不会输出乱码。

## 架构

```
EXT_LOG_INFO("x={}", x)            编译期级别过滤
        │
VariadicLogHandle                  运行时级别判断，然后用 fmt 格式化
        │
LogHandle                          分发到所有 sink
        │
        ├── ConsoleSink ── DefaultFormatter ── 标准输出
        │
        └── EffectiveSink
              EffectiveFormatter（protobuf）
                → zstd 流式压缩
                → AES 加密
                → [ItemHeader | 数据] 追加到 master mmap
                      │  master 使用率 > 80%，或调用 Flush()
                      ▼
                交换 master / slave
                      │  后台线程
                      ▼
                [ChunkHeader | items...] 追加到 {prefix}_{YYYYmmddHHMMSS}.log

decoder：日志文件 → 每个 chunk 做 ECDH 得到密钥 → AES 解密 → zstd 解压 → protobuf → 文本
```

## 环境要求

| 项目 | 版本 |
|---|---|
| 操作系统 | Windows 10/11，x64 |
| 编译器 | Visual Studio 2022（MSVC v143），C++17 |
| CMake | 3.20 及以上 |
| Python | 3.x（运行构建脚本） |

所有第三方库都在 `logger/third_party/` 中，不需要另外安装。

> **Linux：** 已有 Linux 构建脚本和 CMake 分支，但系统工具和 mmap 的 Linux 实现（`sys_util_linux.cc`、`mmap_linux.cc`）还没有编写。

## 构建与测试

```powershell
python script/build_windows.py                    # 构建（Debug）
python script/build_windows.py --test             # 构建并运行全部单元测试
python script/build_windows.py --clean --test     # 清空后全量构建并测试
python script/build_windows.py --config Release   # Release 构建
```

第一次构建需要编译 protobuf 和 cryptopp，耗时几分钟；之后是增量构建。

构建产物在 `build/x64-Debug/`：

| 程序 | 路径 |
|---|---|
| 示例 | `build/x64-Debug/example/Debug/*.exe` |
| 解码器 | `build/x64-Debug/decode/Debug/decoder.exe` |
| 单元测试 | `build/x64-Debug/tests/Debug/*_test.exe` |

只运行部分测试（需要上一次构建带 `--test`）：

```powershell
cd build/x64-Debug
ctest -C Debug -R Decoder --output-on-failure
```

## 使用方法

### 1. 用宏输出到控制台

```cpp
#include "logger/logger.h"
#include "logger/sinks/console_sink.h"

int main() {
    auto sink = std::make_shared<logger::ConsoleSink>();
    auto handle = std::make_shared<logger::VariadicLogHandle>(sink);
    EXT_LOGGER_INIT(handle);                       // 设置全局 handle

    EXT_LOG_DEBUG("不会输出：默认级别是 Info");
    EXT_LOG_INFO("hello {}", "logger");
    EXT_LOG_ERROR("open {} failed, code={}", "config.json", -1);

    handle->SetLevel(logger::LogLevel::kDebug);    // 运行时修改级别
    EXT_LOG_DEBUG("现在可以看到了");

    LOG_LOGGER_INFO(handle, "通过指定的 handle 输出");
}
```

输出：

```
[2026-01-01 12:00:00] [I] [main.cc:9] [1234:5678] hello logger
```

可用的宏：`EXT_LOG_TRACE`、`EXT_LOG_DEBUG`、`EXT_LOG_INFO`、`EXT_LOG_WARN`、`EXT_LOG_ERROR`、`EXT_LOG_CRITICAL`。每个都有对应的 `LOG_LOGGER_xxx(handle, ...)`，用于指定 handle。没有调用 `EXT_LOGGER_INIT` 时，宏什么也不做。

**编译期过滤**：在包含 `logger.h` 之前定义级别（或作为编译选项传入）：

```cpp
#define LOGGER_ACTIVE_LEVEL LOGGER_LEVEL_INFO   // TRACE 和 DEBUG 的调用不会被编译
#include "logger/logger.h"
```

### 2. 加密、压缩的文件日志

```cpp
#include "logger/logger.h"
#include "logger/sinks/effective_sink.h"

int main() {
    logger::EffectiveSink::Conf conf;
    conf.dir = "logs";                 // 输出目录
    conf.prefix = "app";               // 文件名：app_20260101120000.log
    conf.pub_key = "04827405...";      // 服务端公钥，十六进制（65 字节未压缩点格式）
    conf.single_size = logger::megabytes{4};     // 单个文件超过此大小时新建文件
    conf.total_size = logger::megabytes{100};    // 总大小超过此值时删除最旧的文件
    conf.interval = std::chrono::minutes{5};     // 检查总大小的间隔

    auto sink = std::make_shared<logger::EffectiveSink>(conf);
    auto handle = std::make_shared<logger::VariadicLogHandle>(sink);
    EXT_LOGGER_INIT(handle);

    EXT_LOG_INFO("order {} paid, amount={}", 10086, 99.5);
    sink->Flush();                     // 可选：析构时也会调用
}
```

注意：

- 客户端只需要**服务端公钥**。私钥保存在服务端，只在解码时使用。
- 一个目录同一时间只能给一个 `EffectiveSink` 使用，因为缓存文件名（`master_cache`、`slave_cache`）是固定的。
- 公钥无效时，构造函数抛出 `std::invalid_argument`。
- 生成密钥对可以使用 `logger::crypt::GenECDHKey()` 和 `logger::crypt::BinaryKeyToHex()`（见 `example/crypt_example.cc`）。

### 3. 解码日志文件

```
decoder <日志文件> <服务端私钥hex> <输出文件> [pattern]
```

示例：

```powershell
.\build\x64-Debug\example\Debug\logger_example.exe
.\build\x64-Debug\decode\Debug\decoder.exe `
    (Get-ChildItem logger_example_put\*.log)[0].FullName `
    FAA5BBE9017C96BF641D19D0144661885E831B5DDF52539EF1AB4790C05E665E `
    out.txt
```

```
Decoded 100000 logs in 6 chunks -> out.txt
```

默认 pattern 是 `[%l][%D:%S][%p:%t][%F:%f:%#]%v`，输出如下：

```
[I][2026-01-01 12:00:00:257][16672:12304][logger_example.cc:main:48]hello
```

| 占位符 | 含义 |
|---|---|
| `%l` | 级别字母：T D I W E F |
| `%D` | 本地日期时间，`2026-01-01 12:00:00` |
| `%S` | 毫秒部分，`000`–`999` |
| `%M` | 完整的 Unix 时间戳（毫秒） |
| `%p` / `%t` | 进程 ID / 线程 ID |
| `%F` / `%f` / `%#` | 文件名 / 函数名 / 行号 |
| `%v` | 日志内容 |
| `%%` | 一个 `%` 字符 |

私钥错误或文件损坏时，decoder 会输出带文件偏移量的错误信息，删除输出文件，并以退出码 1 结束。

### 4. 自定义 Formatter 或 Sink

```cpp
class JsonFormatter : public logger::Formatter {
public:
    void Format(const logger::LogMsg& msg, logger::MemoryBuf* dest) override {
        dest->assign("{\"msg\":\"");
        dest->append(msg.message);
        dest->append("\"}\n");
    }
};

sink->SetFormatter(std::make_unique<JsonFormatter>());
```

如果要把日志写到其他地方，继承 `logger::LogSink`，实现 `Log`、`SetFormatter` 和 `Flush`。

## 日志文件格式

```
日志文件    : [ ChunkHeader | ItemHeader | 数据 | ItemHeader | 数据 | ... ][ ChunkHeader | ... ] ...

ChunkHeader（144 字节）：magic 0xdeadbeefdada1100 (8) | size (8) | 客户端公钥 (128，前 65 字节有效)
ItemHeader （8 字节）  ：magic 0xbe5fba11 (4) | size (4)
数据                   ：AES( zstd( protobuf EffectiveMsg ) )
```

- 每个 chunk 是一个独立的 zstd 流，解码时不依赖前面的 chunk。
- 每个 chunk 都带有写入它的进程的公钥，所以一个文件里可以有来自不同进程的日志。
- `EffectiveMsg` 字段：level、timestamp（毫秒）、pid、tid、line、file_name、func_name、log_info，见 `logger/proto/effective_msg.proto`。

## 目录结构

```
logger/
├── logger.h                 对外的宏接口（使用时包含这个）
├── log_handle.h             LogHandle：级别过滤 + 分发到 sink
├── log_variadic_handle.h    VariadicLogHandle：fmt 格式化
├── sinks/                   ConsoleSink、EffectiveSink
├── formatter/               DefaultFormatter、EffectiveFormatter
├── compress/                zstd / zlib 流式压缩
├── crypt/                   ECDH 密钥交换、AES
├── mmap/                    内存映射缓存
├── context/                 线程池、任务执行器、定时任务
├── utils/                   页大小、进程/线程 ID、本地时间、文件大小
├── proto/                   effective_msg.proto
└── third_party/             zstd、zlib、protobuf、cryptopp、fmt、googletest
decode/                      解码工具和 DecodeFormatter
example/                     可运行的示例
tests/                       GoogleTest 单元测试，每个 *_test.cc 一个程序
script/                      构建脚本和 protoc
```

## 第三方库

| 库 | 版本 | 用途 |
|---|---|---|
| zstd | 1.5.6 | 压缩 |
| zlib | 1.2.13 | 压缩（备选） |
| protobuf | 21.8 | 二进制日志格式 |
| cryptopp | 8.9.0 | ECDH、AES |
| fmt | 11.0.2 | 格式化（纯头文件） |
| googletest | 1.15.2 | 单元测试 |
