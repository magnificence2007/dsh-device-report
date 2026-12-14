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
> 状态来自既有实施记录。下表按验收环节列出证据和待办。

## 分项验收 {#acceptance-matrix}

| 设备 | 本机 HTTP | 浏览器界面 | 模型对话 | 拔线独立运行 |
| --- | --- | --- | --- | --- |
| [Lemon Read M1](/dsh-device-report/docs/devices/lemon-read-m1/#m1-acceptance) | HTTP 200 | Firefox 显示「开始使用」「添加 API Key」 | 未实测 | 待复测，无拔线验收记录 |
| [荣耀 6X](/dsh-device-report/docs/devices/honor-6x/#honor-acceptance) | HTTP 200 | Firefox 提示需要认证，界面验收待完成 | 未实测 | 待复测，无拔线验收记录 |
| [Redmi Note 2](/dsh-device-report/docs/devices/redmi-note-2/#redmi-acceptance) | 访问链接跳转后 HTTP 200 | Firefox 显示预览版说明，窄屏有元素重叠 | 未实测 | 未通过，USB 断开后服务停止 |
| [小米 15 Ultra](/dsh-device-report/docs/devices/compatibility/#xiaomi-15-ultra) | 只做兼容性检查 | 未实测 | 未实测 | 未实测 |

## 阅读入口 {#reading}

[全部设备](/dsh-device-report/docs/devices/) · [故障排查](/dsh-device-report/docs/troubleshooting/) · [验收交接](/dsh-device-report/docs/handoff/) · [单文件 HTML](../artifacts/dsh-device-report.html)

## 开源借鉴 {#open-source}

| 项目 | 在本项目中的用途 |
| --- | --- |
| [Hugo](https://gohugo.io/) 与 [OINK](https://oink.pgsty.com/) | 从 Markdown 构建静态站，复用 OINK 的数据驱动首页、文档导航和本地搜索。 |
| [Termux](https://termux.dev/) | 提供 Android 本地命令行环境，用来启动和管理 Harness。 |
| [PRoot](https://proot-me.github.io/) | 在无需 root 的情况下运行 Alpine 用户空间。 |
| [Alpine Linux](https://www.alpinelinux.org/) | 提供运行 Node.js 和 Harness 原生依赖所需的 Linux 用户空间。 |

---

本节页面：

- [设备记录](/dsh-device-report/docs/devices/): 按设备查看架构、实施过程和验证边界。
- [故障排查](/dsh-device-report/docs/troubleshooting/): 从 ADB 连接、原生依赖到 Firefox 登录逐层定位。
- [验收交接](/dsh-device-report/docs/handoff/): 定位现有进程、启动脚本、报告下载和下一步验收。
