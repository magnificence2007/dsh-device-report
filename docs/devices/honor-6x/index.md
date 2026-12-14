# 荣耀 6X

> ARM64 部署结果、EMUI 权限现象与浏览器待办。

---

LLMS 索引： [llms.txt](/dsh-device-report/llms.txt)

---

## 环境与结果 {#honor-environment}

型号 `BLN-AL10`，Android 8.0（API 26），EMUI 8.0，ARM64，内核 4.4.23+。使用 ARM64 Termux、PRoot、Alpine 3.23.8、Node.js 24.24.0 和 DSH `0.2.2-rc.5`。

## 问题与修复 {#honor-fixes}

- **USB 安装**。首次收到 `INSTALL_FAILED_ABORTED: User rejected permissions`。用户在手机确认后，以 `adb install --no-streaming` 完成 Termux 安装。
- **网络与进程环境**。ADB 的 `run-as com.termux` 可读写私有文件，但缺少 `inet` 组。切到真实 Termux 会话并在启动 PRoot 前取消 `LD_PRELOAD`。临时经 USB 拉取 Alpine 签名软件包，npm 依赖从已导入缓存离线安装。
- **原生模块**。Koffi 3.1.1 崩溃，换用 3.5.0 ARM64 musl 构建，通过实际原生调用。预构建 `node-pty` 创建终端时崩溃，源码重编译后执行 shell 得到 `pty-ok`。Sharp 和官方 ARM64 内部模块加载器均通过加载测试。

## 验收与待办 {#honor-acceptance}

> [!WARNING]
> 本机服务返回 HTTP 200，HTML 标题正确。Firefox 实际显示 `dsh web authentication required`。重新尝试登录期间手机锁屏，界面验收未完成。

[设备目录](/dsh-device-report/docs/devices/) · [M1 实施记录](/dsh-device-report/docs/devices/lemon-read-m1/) · [网页登录排查](/dsh-device-report/docs/troubleshooting/#browser-auth) · [继续验收](/dsh-device-report/docs/handoff/#honor-next)
