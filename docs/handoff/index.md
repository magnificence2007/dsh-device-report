# 验收交接

> 定位现有进程、启动脚本、报告下载和下一步验收。

---

LLMS 索引： [llms.txt](/dsh-device-report/llms.txt)

---

## 启动与可复用路径 {#launch-paths}

M1 和荣耀 6X 可在 Termux 运行 `dshbook`，再用浏览器打开终端打印的完整地址。先检查是否已有进程。

| 设备 | Termux 私有路径 |
| --- | --- |
| Lemon Read M1 | 启动脚本 `/data/data/com.termux/files/usr/bin/dsh-book`，别名 `dshbook`；Alpine 根目录 `/data/data/com.termux/files/home/dsh-alpine-323` |
| 荣耀 6X | 启动脚本 `/data/data/com.termux/files/usr/bin/dshbook`；`dshstart` 将输出写入 Termux 的 `~/dsh-web.log`；Alpine 根目录 `/data/data/com.termux/files/home/dsh-alpine` |

## 荣耀 6X 下一步 {#honor-next}

- 确认 ADB、手机解锁和亮屏，核对现有 Harness 进程和当前终端链接。
- 在 Firefox 完成网页登录，验收到「开始使用」或「添加 API Key」。
- 用户自行完成 DeepSeek 账号登录或 API Key 配置，再发送测试消息。记录纯文本对话与工具调用各自的结果。

> [!IMPORTANT]
> 完整启动链接带有登录 token。交接时只记录结果和错误文字。账号凭据由用户在设备本地填写。

## Redmi Note 2 下一步 {#redmi-next}

恢复 ADB 后核对旧版 `dshstart` 和仍未推送的电脑端改进版。保存旧版，再用明确的验收条件测试：结束 ADB 会话并拔线后，设备本机浏览器仍能访问 Harness。随后处理窄屏重叠，验证登录、模型对话与工具调用。见[实测结果与文件位置](/dsh-device-report/docs/devices/redmi-note-2/#redmi-acceptance)。

## 单文件报告 {#offline-report}

[打开或保存离线 HTML](../../artifacts/dsh-device-report.html)。离线报告包含各设备和排查章节，可用目录在文件内跳转。

[返回总览](/dsh-device-report/docs/) · [荣耀实施详情](/dsh-device-report/docs/devices/honor-6x/) · [故障排查](/dsh-device-report/docs/troubleshooting/)
