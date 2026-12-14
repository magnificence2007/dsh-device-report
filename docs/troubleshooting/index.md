# 故障排查

> 从 ADB 连接、原生依赖到 Firefox 登录逐层定位。

---

LLMS 索引： [llms.txt](/dsh-device-report/llms.txt)

---

## 部署顺序 {#deployment}

1. 用 `adb devices -l` 确认目标和授权状态。读取 Android API、`ro.product.cpu.abilist`、内存与空间。
2. 选择同架构的 Termux 和 Alpine。固定版本并核对下载校验值，再安装 PRoot、Node.js 与 Harness。
3. 优先测试 CLI 和原生模块，再启动只监听 `127.0.0.1:3080` 的 Web 服务。
4. 核验完整登录链接的 HTTP 响应、真机浏览器和模型配置入口。
{.steps}

## USB、网络与文件系统 {#transport}

| 现象 | 优先检查 |
| --- | --- |
| Windows 列出 MTP，ADB 列表为空 | 解锁、确认 USB 调试与授权，检查实际调试接口 |
| ADB 安装被系统拒绝 | 在手机确认系统弹窗，荣耀 6X 使用非流式安装后成功 |
| Alpine DNS 或回环连接失败 | 区分 DNS 无响应与辅助进程缺少 `inet`，在 Termux 本身执行网络操作 |
| PRoot 无法执行 Alpine 的 `env` | 核对架构和链接器。荣耀 6X 实测取消 `LD_PRELOAD` 后恢复 |
| `link()` 返回 Permission denied | 在真实数据目录测试 PRoot 的硬链接兼容选项 |

## Android 5.0.2 的离线部署与断线 {#android-5}

Redmi Note 2 实测遇到 APK v1 签名、旧链接器 `DT_HASH`、设备时钟与网络认证问题。它采用 Android 5 版 Termux、旧 API 构建的 PRoot 和电脑预取依赖。见[该机安装记录](/dsh-device-report/docs/devices/redmi-note-2/#redmi-install)。

若启动后日志为空且进程以 0 退出，可检查 stdin 是否提前关闭。浏览器曾成功渲染仍需另验拔线常驻，见 [Redmi Note 2 交接](/dsh-device-report/docs/handoff/#redmi-next)。

## 浏览器只显示英文 {#browser-auth}

看到 `dsh web authentication required` 时，浏览器已经连到服务。先确认进程还在，复制终端当前打印的**完整链接**，在 Firefox 地址栏内打开。直接打开裸地址缺少首次登录信息。

如果再次落到 401，可测试随机路径、短时存在的本机回环页，让用户在浏览器内点击登录链接。关闭临时通道后再验证正常入口。M1 实测成功，荣耀 6X 尚未验证。

[返回总览](/dsh-device-report/docs/) · [M1 实测](/dsh-device-report/docs/devices/lemon-read-m1/) · [荣耀交接](/dsh-device-report/docs/handoff/#honor-next)
