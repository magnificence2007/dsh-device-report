# Lemon Read M1

> Boyue 电子书的 ARMv7 部署、兼容修复与实测结果。

---

LLMS 索引： [llms.txt](/dsh-device-report/llms.txt)

---

## 环境与结果 {#m1-environment}

型号 `Likebook-S61P`，Android 8.1（API 27），Linux 4.4.138。系统只提供 32 位 ARM 应用 ABI，识别到约 947 MiB 内存。DSH 使用 `0.2.2-rc.5`。

## 问题与修复 {#m1-fixes}

- **安装架构**。常见 ARM64 APK 无法用于这台设备。改用 ARMv7 Termux、Alpine 3.23.8 和 Node.js 24.24.0。
- **安装内存**。设备端 npm 并行解包时可用内存降到约 20 MiB，终止了卡住的任务。电脑预取依赖，通过 USB 导入，再用 Termux 逐包核对并解包，最终校验并导入 663 个包。
- **文件持久化**。Android 拒绝创建硬链接。启用 PRoot `--link2symlink`，并实测删除源链接后仍可读到目标内容。
- **原生依赖**。源码重编译 `node-pty`。Koffi 3.5.0 加上 ARM 汇编函数的符号类型后，通过 `getpid()` 调用。使用 Node 已暴露的五个内部模块入口，替代 Harness 启动代码里缺少 ARM32 构建的加载模块。图片依赖使用匹配版本的 WebAssembly 构建，单像素 PNG 测试通过。

## 验收 {#m1-acceptance}

Harness 在设备回环地址返回 HTTP 200。通过一次性回环页面在 Firefox 内打开登录链接，最终显示「开始使用」「添加 API Key」。从 Alpine 请求 DeepSeek API 收到未认证的 HTTP 401，验证了联网路径。账号登录和模型对话未实测。

[设备目录](/dsh-device-report/docs/devices/) · [荣耀 6X](/dsh-device-report/docs/devices/honor-6x/) · [网页登录排查](/dsh-device-report/docs/troubleshooting/#browser-auth) · [启动脚本](/dsh-device-report/docs/handoff/#launch-paths)
