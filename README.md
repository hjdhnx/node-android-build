# node-android-build

用 GitHub Actions 编译**钉死版本（默认 24.12.0）** 的 Node.js for Android，产出自包含二进制
（`--partly-static`，不依赖 termux 环境，可在普通 Android 上直接运行）。

方法参考 **termux-packages 的 [`nodejs-lts` 包](https://github.com/termux/termux-packages/tree/master/packages/nodejs-lts)**
（活跃维护，当前 LTS v24.x）与 node 官方的 `android_configure.py`。
不再依赖已停更的 [zongou/build](https://github.com/zongou/build)（停留在 node 21.x）。

## 为什么需要自己编译

- Node.js 官方 dist 不提供 Android 产物（`nodejs.org/dist` 只有桌面/嵌入式平台）
- termux 的 node 包依赖共享库（openssl/icu 等），无法在普通 Android 上运行
- 需要的是 `--partly-static` 的独立二进制（如 Sub-Store 模块直接使用 `bin/node`）

## 产物

每次构建产出 `node-android-<arch>-<version>.tar.xz`，**release 按 node 大版本归档**：
每个大版本一个 release tag（`node-android-arm64-24` / `node-android-arm-24` / `node-android-x64-26` / …），
该大版本的每个小版本是一个 asset（`node-android-arm64-24.19.0.tar.xz` / `node-android-arm64-24.19.1.tar.xz` / …），
**历史版本全部保留**，可随时回退下载：

```
nodejs-v24.19.0-android-arm64/
└── bin/
    └── node        # 自包含 node 二进制
```

## 使用

### GitHub Actions（推荐）

- 手动触发：Actions → Build Node.js for Android → Run workflow，可选
  - `node_version`：`24.12.0`（**默认，钉死，实测通过**）/ 主版本如 `24` / 完整版本如 `24.19.0`
  - `target_arch`：`all`（默认，**全部 4 架构**）/ `arm64` / `arm` / `x64` / `ia32`
  - `ndk_version`：`recommended`（默认，查仓库 [ndk-recommended.json](ndk-recommended.json)
    按 node 大版本取推荐 NDK，未登记则用 runner 默认）/ `latest`（运行 [scripts/ndk.py](scripts/ndk.py)
    从 Google 官方清单解析**最新稳定版**）/ 具体版本如 `r29` / 留空 = 用 runner 默认 NDK
    （推荐版本下载失败会自动回退 runner 默认）
- **定时触发已关闭**（原为每月 5 日自动追最新 LTS）。原因：定时任务自动解析到
  node 26.14.0，v8.gyp 在 Android 交叉编译下 ninja 报
  `gen/inspector-generated-output-root/src/inspector/protocol/Protocol.cpp: missing and no known rule to make it`，
  4 架构全红。现策略：**版本手动钉死，需要升级时手动触发并指定版本**。
- 已发布过的版本自动跳过（不重复构建）
- **历史版本全部保留**：release 按大版本归档（`node-android-<arch>-<major>`），
  每个小版本一个 asset，同名跳过、新版本追加

### 本地构建

```sh
# 需要: NDK、curl、tar、xz、python3、ninja
export ANDROID_NDK_HOME=/path/to/android-ndk
./build.sh                          # 默认 24.12.0 + arm64
NODE_VERSION=24 TARGET_ARCH=arm ./build.sh
```

## 环境变量

| 变量 | 说明 | 默认 |
| --- | --- | --- |
| `NODE_VERSION` | 完整版本（默认 `24.12.0`）/ 主版本 / `lts`(=24.x 线最新) | `24.12.0` |
| `TARGET_ARCH` | `arm64` / `arm` / `x64` / `ia32` | `arm64` |
| `ANDROID_SDK_VERSION` | Android API 级别 | `24` |
| `ANDROID_NDK_HOME` | NDK 路径（未设置时自动找 Actions 预装） | - |
| `OUT_DIR` | 输出目录 | `./out` |
| `NODE_BUILD_BACKEND` | `ninja` / `make` | `ninja` |
| `NODE_STRIP` | `1` = 用 llvm-strip 精简二进制 | `0` |

## 构建要点（对比 termux 的差异）

termux 编译 node 用的是共享库（`--shared-openssl --shared-icu ...`），依赖 termux 环境；
本仓库改为**全部内置**（bundled openssl/zlib/ICU/uv，`--partly-static`），产物独立可跑。

`patches/` 按 **node 大版本**分目录，每版一套独立的 termux patch + stub（24 对 24.19.0、26 对 26.6.0 实测可应用；
termux 来源：nodejs-lts 包 24.x / nodejs 包 26.x）：

```
patches/
├── 24/
│   ├── termux/       # 24.x 版补丁集 (12 个)
│   └── stubs/        # 24.x 版 stub (cpu-features.h)
├── 26/
│   ├── termux/       # 26.x 版补丁集 (12 个)
│   ├── stubs/        # 26.x 版 stub (cpu-features.h)
│   └── custom/       # 26.x 版专属构建配置 (见下)
└── BLACKLIST.md      # termux 黑名单分类 (适用于所有版本)
```

build.sh 按解析出的版本号自动选 `patches/<大版本>/`；没有专属目录时回退到最新一套并告警。
`custom/configure-args`：该大版本的**额外 configure 参数**（每行一个，`#` 注释/空行跳过），
用于把版本差异收在补丁目录里、build.sh 保持通用——例如 26 的
`--v8-disable-temporal-support`（Temporal 是 Rust 实现，Android 交叉编译 cargo 只有
host target 编不出 aarch64，禁用该实验性功能）。
下表为通用说明（24/26 两套内容一致，唯一差异：26 版 trap-handler patch 对应 v8 新结构）：

| Patch | 作用 |
| --- | --- |
| `deps-v8-src-trap-handler-trap-handler.h.patch` | v8 trap-handler 在 Android 上不支持（交叉编译会走到模拟器分支） |
| `tools-gyp-pylib-gyp-generator-ninja.py.patch` | ninja 交叉编译 host/target 中间目录冲突 |
| `tools-v8_gypfiles-v8.gyp.patch` | v8 在 Android 上链接 `-latomic`；补 platform-linux.h 源文件 |
| `tools-v8_gypfiles-toolchain.gypi.patch` | v8 日志输出到 stdout；移除 arm64 分支保护参数（旧 NDK 兼容） |
| `common.gypi.patch` | 移除已失效的 `android_ndk_path/cpufeatures` 引用（NDK r26+ 已删该库） |
| `fix_multiple_definitions.patch` | libuv `uv_get_free_memory` 重复定义 |
| `deps-uv-uv.gyp.patch` | libuv `__USE_GNU` 等 Android 编译修正 |
| `deps-uv-src-unix-process.c.patch` | 子进程 spawn 移除 setuid/setgroups（Android 下不可用） |
| `deps-uvwasi-src-uvwasi.c.patch` | uvwasi 上游已接受的修复 |
| `avoid-ficlone-ioctl.patch` | Android 不支持 FICLONE ioctl |
| `src-node_internals.h.patch` | 启用 POSIX credentials API（getuid 等） |
| `src-node_report.cc.patch` | `uv_get_cpu_info` 失败时 node_report 崩溃修复 |

**未采用**的 termux 专属项见 [patches/BLACKLIST.md](patches/BLACKLIST.md)
（黑名单共 20 个：termux 路径硬编码 / `__TERMUX__` 守卫 / 测试用例三类）。

**额外处理**（termux 用共享库所以碰不到的问题）：

| 问题 | 处理 |
| --- | --- |
| 内置 zlib 的 `cpu_features.c` 需要 `<cpu-features.h>`，NDK r26+ 已移除该库 | `patches/<大版本>/stubs/cpu-features.h` 提供最小 stub（禁用 CRC32/PMULL SIMD，安全） |
| node.gyp 自身也带 `-mbranch-protection=standard` | sed 移除 |
| API < 28 时 `aligned_alloc` 不存在（cctest 用） | CFLAGS 加 `-Daligned_alloc=memalign` |
| v8 的 host 工具链要求较新 LLVM（Ubuntu 自带太旧） | 从 `deps/v8/DEPS` 解析 Google 钉定的 LLVM 构建，失败回退 gcc |

> node 大版本升级时 v8/构建系统可能变化，个别补丁可能失效。
> build.sh 对所有补丁「尽力应用，失败告警 + sed 兜底」，不会因补丁失败中断，
> 但请留意构建日志中的 `[!]` 警告，必要时对照 termux 更新 `patches/<大版本>/termux/`。

## NDK 推荐版本（手动维护）

**数据来源**：[Google Android 仓库清单 repository2-3.xml](https://dl.google.com/android/repository/repository2-3.xml)
（所有 NDK 版本及下载地址的权威来源；本仓库 workflow 的下载 URL 即 `android-ndk-<rXX>-linux.zip`）。

**为什么按 node 大版本分开**：不同 node 的 v8 对 libc++ 要求不同——
node 26 的 v8 用到 `std::atomic_ref`（LLVM 19+ 才有），所以 NDK r27 编不了 26；
node 24 用 r27 即可。推荐列表登记了才下载安装，未登记的大版本直接用 runner 默认 NDK（省下载）。

**更新流程**（新 node 大版本转 LTS 或构建报 libc++ 缺特性时）：
1. 查 repository2-3.xml 的最新稳定 NDK 版本
2. 用该 NDK 手动触发一次单架构构建验证
3. 通过后把版本登记进 `ndk-recommended.json`（如 `"26": "r29"`），提交即可，
   workflow 无需改动

## 维护指南

这个仓库是「构建脚本 + 补丁集」的轻量仓库，**定时触发已关闭**，构建全部手动触发：

- **日常无例行任务**：没有 schedule，不会自动构建。需要新版本时手动触发。
- **主动构建**：Actions → Run workflow，选版本（默认 `24.12.0` / 主版本 / 完整版本）和架构（`all` 或单个）。
  已发布过的版本会自动跳过，只补缺失的。
- **想升级 node 小版本**（如 24.12.0 → 24.23.0）：手动触发时填具体版本号，
  先选单架构 `arm64` 验证，绿了再跑 `all`。补丁集按大版本复用，小版本一般直接可用。
- **Node 出新 LTS 大版本时**（如 27 转 LTS / 新大版本）：这是唯一需要动手的时候。
  1. 手动触发一次构建（先选单架构如 `arm64`，省时间）
  2. 看构建日志里的 `[!]` 警告——通常会有几个 termux 补丁失效
  3. 去 [termux-packages](https://github.com/termux/termux-packages/tree/master/packages)
     对照更新 `patches/<新大版本>/termux/`（termux 跟进新版本比我们快，直接抄它的 patch）：
     先 `cp -r patches/<最近版本> patches/<新大版本>`，再把失效的 patch 换成 termux 新版；
     `patches/<新大版本>/stubs/` 保持同步即可（内容一般不变）；
     构建系统级的版本差异（如新大版本的 configure 参数）写进
     `patches/<新大版本>/custom/configure-args`，不用改 build.sh
  4. 确认 4 架构都绿后再把 `build.yml` / `build.sh` 的默认版本改到新版本并打 commit
- **已确认可用的组合（勿随意更换）**：node **24.12.0** + runner 默认 NDK **27.3.13750724**，
  2026-11-20 实测通过。node 26.x 的 v8.gyp 在 Android 交叉编译下会挂
  （ninja 报 `gen/inspector-generated-output-root/src/inspector/protocol/Protocol.cpp: missing and no known rule`）。
- **产物安全**：二进制全在 GitHub Releases，历史版本不删；仓库本身只存脚本和补丁，很轻。

## 许可

MIT（Node.js 本体为 MIT；补丁来自 termux-packages（GPL-3.0 仓库）的 nodejs-lts / nodejs 包）。
