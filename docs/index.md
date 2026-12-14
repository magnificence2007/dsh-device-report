# 实施文档

> 设备对比、实施故障与验收结果。

---

LLMS 索引： [llms.txt](/dsh-device-report/llms.txt)

---

## 设备状态总览 {#status}

| 设备 | 系统与应用架构 | 最后记录 |
| --- | --- | --- |
| [Lemon Read M1](/dsh-device-report/docs/devices/lemon-read-m1/) | Android 8.1 · ARMv7 | 本机服务与 Firefox「开始使用」界面已验证 |
| [荣耀 6X](/dsh-device-report/docs/devices/honor-6x/) | Android 8.0 · ARM64 | 本机 HTTP 200，Firefox 网页登录待完成 |
| [小米 15 Ultra](/dsh-device-report/docs/devices/compatibility/#xiaomi-15-ultra) | Android 17 · ARM64 | 已做 DSH Go 兼容性检查 |
| [Redmi Note 2](/dsh-device-report/docs/devices/redmi-note-2/) | Android 5.0.2 · ARM64 | 已验证 Firefox 渲染，USB 断开后服务停止 |

> [!NOTE]
> 状态来自实施记录。两台已部署设备均未实测模型对话。

## 阅读入口 {#reading}

[全部设备](/dsh-device-report/docs/devices/) · [故障排查](/dsh-device-report/docs/troubleshooting/) · [验收交接](/dsh-device-report/docs/handoff/) · [单文件 HTML](../artifacts/dsh-device-report.html)

---

本节页面：

- [设备记录](/dsh-device-report/docs/devices/): 按设备查看架构、实施过程和验证边界。
- [故障排查](/dsh-device-report/docs/troubleshooting/): 从 ADB 连接、原生依赖到 Firefox 登录逐层定位。
- [验收交接](/dsh-device-report/docs/handoff/): 定位现有进程、启动脚本、报告下载和下一步验收。
