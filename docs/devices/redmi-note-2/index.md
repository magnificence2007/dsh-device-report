# Redmi Note 2

> Android 5.0.2 上的离线部署、旧内核兼容、Firefox 验收与断线待办。

---

LLMS 索引： [llms.txt](/dsh-device-report/llms.txt)

---

## 环境与结果 {#redmi-environment}

| 项目 | 实施记录 |
| --- | --- |
| 设备 | 小米 Redmi Note 2，代号 `hermes` |
| 系统 | Android 5.0.2（API 21），MIUI 9.5.2.0，Linux 3.10.61，无 root |
| 应用 ABI | `arm64-v8a`、`armeabi-v7a`、`armeabi` |
| 资源 | 约 1.83 GiB 内存，记录中 `/data` 余约 1.1 GB |
| 运行栈 | Termux 0.119.0-beta.3（`apt-android-5`）、PRoot 5.1.107-23（`termux-main-21`）、Alpine 3.23.8 aarch64、Node.js 24.24.0、npm 11.11.0、DSH 0.2.2-rc.5 |

记录覆盖 2026-12-12 至 2026-12-14，由另一位 agent 根据 ADB、日志及截图整理。本页沿用该轮证据。

## 安装和兼容处理 {#redmi-install}

1. Termux 0.118.3 的 ARM64 APK 在 Android 5.0.2 上报解析失败。改用 `apt-android-5` 变体，核对 v1 签名条目和 minSdk 21。MIUI 拒绝直接 ADB 安装，用户通过系统安装器确认后成功。
2. 新 PRoot 构建报 `empty/missing DT_HASH`。旧动态链接器需要 SysV `.hash`，于是换用 `termux-main-21` 提供的 PRoot、libtalloc 和 libandroid-shmem，并核对 ELF 哈希段。Termux 侧还需设置库搜索路径。
3. 因系统 Wi-Fi 设置页白屏、校园网认证重定向以及设备时钟错误导致 TLS 校验失败，改为电脑下载后经 USB 离线导入。运行时 36 个 Alpine 软件包按文件大小核对，原记录的本地安装用了 `--allow-untrusted`，这一步没有验证 APK 包签名。
4. PC 端准备 ARM64 musl 的 npm 依赖树。Windows 打包过慢，改为直接 `adb push` 目录，再由 Termux 用 `cp -a` 落盘。全量传输约 933.8 MB、用时 12 分 51 秒，设备复核同为 93,638 个文件。
5. Koffi 3.1.1 加载崩溃，替换为 3.5.0 ARM64 musl 构建。预编译 node-pty 创建终端时崩溃，使用离线工具链重编译后，测试 shell 输出 `pty-ok` 并返回预设退出码 7。Sharp 的 ARM64 musl 构建可加载。设备时钟曾导致构建文件时间戳处于未来，编译前修正了相关时间戳。
{.steps}

## 启动与浏览器 {#redmi-browser}

非交互 ADB 会话的 stdin 提前结束时，DSH 会以退出码 0 静默关闭。实施中用持续输入管道保活，冷启动约 90–100 秒，然后监听设备回环地址 `127.0.0.1:3080`。

自带 Chromium 57 显示白页。Firefox 143.0.4 ARM64 通过 MIUI 安装器安装成功，使用其接收 VIEW Intent 的入口打开链接。原实施记录通过 Cookie 探针确认，Firefox 在这条外部导航的重定向链里没有回传 Strict Cookie；该设备经本地 SameSite 兼容改动后打开了页面。这是该机的历史改动，荣耀 6X 尚未验证同一处理。

## 验收与待办 {#redmi-acceptance}

| 验收项 | 结果 |
| --- | --- |
| CLI | `dsh --version` 返回 `0.2.2-rc.5` |
| 本机 HTTP | 裸地址 401，当前访问链接 303 跳转后 200，标题为 DeepSeek Harness |
| 手机界面 | Firefox 显示「预览版说明」，窄屏下仍有元素重叠 |
| 账号登录、模型对话、Harness 工具调用 | 未实测 |
| 拔掉 USB 后独立运行 | 未通过验收。原记录中 USB 掉线后服务停止，原因尚未证实 |

> [!WARNING]
> 根因仍待复测。改进版启动脚本保存在电脑上，尚未推送到设备。下一步是恢复连接并验证脱离 ADB 会话后仍可访问本机网页，然后完成窄屏、账号与模型测试。

## 可复用文件 {#redmi-files}

在原实施工作区中，`termux-dl/dshstart` 是未推送的改进版；同目录下的 `dshurl`、`dsh-web-run` 可供参考。`apk-dl/resolve.py` 和 `apk-dl/packages.json` 是离线解析脚本及运行时清单。原始交接文件为 `Redmi_Note_2_DSH_Implementation_Report.md`。

设备上的旧版启动脚本记录为 `/data/data/com.termux/files/usr/bin/dshstart`，同目录有 `dshurl`；Alpine 根目录为 `/data/data/com.termux/files/home/dsh-alpine`。这些设备路径本次未重新核对。

[设备目录](/dsh-device-report/docs/devices/) · [故障排查](/dsh-device-report/docs/troubleshooting/#transport) · [验收交接](/dsh-device-report/docs/handoff/#redmi-next)
