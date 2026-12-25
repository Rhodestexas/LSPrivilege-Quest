# LSPrivilege-Quest

[English](README.md)

LSPrivilege-Quest 是一款面向 Quest 的模块化内核临时提权工具，用于在支持的内核上获取临时 root 并交接给 KernelSU。所有与内核相关的地址、偏移、slab 几何、trace 事件 ID、XFRM 参数和重试/触发时序都在运行时从 HOCON 配置解析为 PRIV1 v2 二进制段加载，原生程序中不包含编译期目标地址。

## 声明

该项目目前仅维护 Quest 3 / Quest 3S（未经测试）设备，其他设备请参考[原项目 LSPrivilege](https://github.com/LSPosed/LSPrivilege)。

## 漏洞后端

| 后端 | 漏洞 | 匹配方式 | 说明 |
|---|---|---|---|
| `dirty_frag` | CVE-2026-43284 | `kernel_version = "5.10.240"` 匹配；exploit 本体按内核版本系列匹配 | 篡改 page cache，触发厂商模块加载，再通过与内核大版本号绑定的内置 `ksud late-load --kmi <kmi>` 交接。需要由 App UID 创建 XFRM ESP-in-UDP transform。 |
| `cve_2026_143466` | CVE-2026-143466 | `build_id`（内部 ROM 构建号）+ `uname_exact`；exploit 本体按内核版本系列匹配 | 基于 tracefs 与 socket 回收的 UAR 链；需要 shell UID（uid 2000）的 tracefs 访问权限（Shizuku 或等价 shell 会话），并在取得 root 后使用与方案/内核大版本号绑定的 `ksud` 完成 handoff。 |

两个后端分别在独立的 PRIV1 v2 route 段携带完整内核配置（`route.dirty_frag`、`route.cve_2026_143466`）。内置资源按“方案 + 内核大版本号”绑定，例如 `assets/dirty_frag/5.10/`、`assets/uar143466/5.10/`，同一 5.10 内核共用同一套模块与 `ksud`。当前 Dirty Frag 配置使用 `match { kernel_version = "5.10.240" }`，因此同一内核号但 `-g...` 后缀不同也能匹配；UAR 配置以内部 ROM 构建号为依据（`match { build_id = "52345320035400520" uname_exact = "5.10.240-g55be3759aea4" }`），id/文件名使用该内部号（例如 `uar143466-quest3-52345320035400520`），因为其偏移参数与具体构建绑定。exploit 本体资源（`ksud`、`dirty_frag.ko`、`root_payload` 等）按内核版本系列（如 `5.10`）放在 `assets/<方案>/<版本>/` 下选择。

## 使用方式（Quest 3 + SukiSU-Nova）

> **先看这里：**
> - 这台 Quest 3（内核 `5.10.252-g3da587732ff5`，build `53145330037100520`）使用 **SukiSU-Nova v3.0.0** 管理器。
> - **每次设备重启后 root 都会失效**，重新执行一次[重启后重新 root](#重启后重新-root每次重启后做一次)即可。
> - 首次需要安装：SukiSU-Nova v3.0.0、本 fork 的最新 LSPrivilege-Quest APK、Shizuku。

当前内核使用 UAR（`cve_2026_143466`）方案。它需要 shell 身份（uid 2000）访问 tracefs，因此要通过 **Shizuku** 运行；取得 root 后由 App 内置的 `ksud late-load --kmi quest3su` 加载匹配当前内核的 `quest3su.ko`，并交接给 SukiSU-Nova。

### 首次准备（只做一次）

1. 安装 **SukiSU-Nova v3.0.0** 管理器 APK（包名 `com.sukisu.nova`）：
   下载官方 Release 的 `SukiSU_Nova_v3.0.0_35000-arm64-v8a-release.apk`：
   https://github.com/SukiSU-Nova/SukiSU-Nova/releases/tag/v3.0.0
   ```bash
   adb install -r SukiSU_Nova_v3.0.0_35000-arm64-v8a-release.apk
   ```
2. 安装 **本 fork 的最新 LSPrivilege-Quest APK**（已内置当前内核的 profile、修复后的原生库，以及内置匹配 `quest3su.ko` 的 SukiSU-Nova 版 `ksud`）：
   下载：https://github.com/Rhodestexas/LSPrivilege-Quest/releases/tag/pre-release （文件 `LSPrivilege-release.apk`）
   ```bash
   adb install -r LSPrivilege-release.apk
   ```
   > 如果头显里装的是旧版 LSPrivilege-Quest，必须覆盖安装这个 APK；旧版里的 `ksud` 无法加载 SukiSU-Nova。
3. 安装 **Shizuku**（包名 `moe.shizuku.privileged.api`）：
   https://github.com/RikkaApps/Shizuku/releases
4. 确认 Quest 3 已开启开发者模式与 USB 调试。

### 重启后重新 root（每次重启后做一次）

1. 用数据线把 Quest 3 连到电脑，确认 ADB 能识别：
   ```bash
   adb devices
   ```
2. 启动 Shizuku 服务（设备重启后 Shizuku 会停止，必须重新启动）：
   ```bash
   adb shell sh /storage/emulated/0/Android/data/moe.shizuku.privileged.api/start.sh
   ```
   如果提示脚本不存在，先在头显中打开 Shizuku App，按界面提示启动（可用无线调试），然后再回到 LSPrivilege。
3. 在头显里打开 **LSPrivilege**，检查以下项目：
   - 内核显示 `5.10.252-g3da587732ff5`，状态显示 **配置已就绪** 或 **Shizuku 已就绪**；
   - `利用方案`：选 **UAR-Quest3 (CVE-2026-143466)**（保持“自动”也可以）；
   - `通过 Shizuku 执行`：打开；如果提示未授权，按弹窗授予 Shizuku 权限；
   - `根管理器`：保持 **自动（推荐）**（会自动识别 SukiSU-Nova）。
4. 点击 **执行**，等待完成（日志中会出现 `kernelsu.ko loaded successfully` / `root handoff complete`）。执行过程中不要锁屏或关闭 App。
5. 打开头显里的 **SukiSU-Nova** 管理器，确认已激活（内核版本应显示 `30201`）。第一次使用时，在管理器里给需要 root 的应用授权。
6. 需要时可在电脑上验证：
   ```bash
   adb shell su -c id
   ```
   看到 `uid=0(root)` 即成功（首次请求 root 时可能需要在头显的 SukiSU-Nova 弹窗里允许）。

### 注意事项

- **重启后 root 消失是正常的**：这是 LKM 临时 root，不是永久刷入内核。重新执行上面的步骤即可，APK 无需重装；已安装的模块和 `/data/adb` 下的授权记录会保留。
- 同一个开机周期内已经加载成功后，不要重复执行 UAR。
- 如果 Shizuku 未启动，App 会提示“Shizuku 未就绪，请点击状态卡启动或授权”。
- 设备系统升级后，`uname -r` 或 build 号会变化，当前 profile 和 `quest3su.ko` 会失效，需要重新生成 profile 并构建匹配的模块。
- 备选：不用 App 时，也可以按下方“命令行工具”通过 `adb shell` 手动运行 `liblsprivilege.so`，前提是 profile、`root_payload`、`ksu_kmi` 和内置新版 `quest3su.ko` 的 `ksud` 都已放到工作目录。

## 添加内核配置

内置配置位于 `app/src/main/assets/kernel_profiles/`，并在 `index.conf` 注册。schema v2 策略声明 `pipeline`、`match`、`strategy` 以及后端专属的 `route.<token>` 配置，支持十六进制和十进制无符号 64 位值。

```sh
python3 build.py profiles     # 导出 HOCON -> PRIV1 .bin 到 build/kernel-profiles/
```

App 在 profile-core 中解析同一份 HOCON 并以 PRIV1 v2 传给原生进程。移植其他内核时请从该内核推导符号、偏移、slab 参数并新增配置，不要在原生漏洞代码中硬编码目标常量。

## 命令行工具

<details>
<summary>使用导出的配置运行原生程序</summary>

需要 Android NDK、`make`、Gradle 和 ADB。UAR 后端还需要把 `root_payload`、`ksud`、`ksu_kmi` 推入同一工作目录下的 `uar143466/`：它们来自新版 APK 的 `assets/uar143466/5.10/`（`root_payload`、`ksud`、`kmi`，`kmi` 改名为 `ksu_kmi`），其中 `ksud` 必须是内置匹配 `quest3su.ko` 的 SukiSU-Nova 版本。Dirty Frag 建议直接通过 App 运行（由 App 创建 XFRM transform 并准备资源）。

```sh
python3 build.py userspace
python3 build.py profiles
adb push build/jniLibs/arm64-v8a/liblsprivilege.so /data/local/tmp/lsprivilege/liblsprivilege.so
adb push build/kernel-profiles/<id>.bin /data/local/tmp/profile.bin
adb shell chmod 755 /data/local/tmp/lsprivilege/liblsprivilege.so
adb shell 'cd /data/local/tmp/lsprivilege && LSPRIVILEGE_HOME=$PWD ./liblsprivilege.so --load-prebuilt-profile /data/local/tmp/profile.bin'
```

</details>

<details>
<summary>构建并运行 offset extractor</summary>

需要 Rust，支持 boot 镜像、完整 OTA ZIP 或 HTTP(S) URL。

```sh
python3 build.py extract
build/extract/release/lsprivilege-extract boot.img --xbl-config xbl_config.img --format conf --out profile.conf
```

</details>

## 参考

- [原生核心说明](userspace/core/README.md) 与 [添加组件](docs/development/adding-a-component.md)
- [交接说明](docs/development/HANDOVER.md)

## 致谢与许可

- [`kernel/`](kernel/README.md) 下文件采用 [GPL-2.0-only](kernel/LICENSE)。
- 其余仓库代码采用 [GPL-3.0-or-later](LICENSE)。
- Dirty Frag（CVE-2026-43284）基于 [diabl0w/DFRoot](https://github.com/diabl0w/DFRoot)。
- UAR（CVE-2026-143466）基于 [RebirthRoot](https://github.com/xplicit-dev/RebirthRoot)。
