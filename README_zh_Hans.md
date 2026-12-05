# Qwen Code：Ace 独立品牌扩展目录

使用厂商市场仓库的完整 GitHub URL 和扩展名安装单个条目，例如 `qwen extensions install https://github.com/AceDataCloud/AceDataCloudQwenCode:google-search-by-ace-data-cloud`。目录快照仅复用独立扩展已固定提交中的运行文件，`source-lock.json` 记录提交及文件校验和。

Qwen Code 0.28.7 的扩展列表显示安装标识。例如产品 **Suno** 仍使用 `suno-by-ace-data-cloud` 安装、更新和卸载。


使用完整 URL 指定厂商市场。Qwen Code 0.28.7 可能把仅含市场别名的写法当作 npm 包。转换后的安装保留工具及 QWEN.md；较早的扩展若需原生敏感设置界面，请直接从其 Git 仓库安装，市场转换不会导入原生 `settings` 声明。

## FLUX 图像与 Tripo 3D 模型

按需选择 FLUX 图像与视频工具，或 Tripo 3D 模型工具。安装后可以先查看内置使用指引。

| 产品与使用说明 | 安装 ID | 首次使用 |
| --- | --- | --- |
| <img src="extensions/flux/assets/icon.png" width="28" alt=""> [FLUX](https://github.com/AceDataCloud/FluxQwenCode/blob/23c44dd9c3d88dab635c868d1081f2b0329d78fe/readme/README_zh_Hans.md) | `flux` | `flux_list_models` |
| <img src="extensions/tripo/assets/icon.png" width="28" alt=""> [Tripo 3D](https://github.com/AceDataCloud/TripoQwenCode/blob/2cdc55f5506c710efb0f7c747c6d0a1fff32a65c/readme/README_zh_Hans.md) | `tripo` | 查看工具说明 |

## Kling、Veo 和 Wan 独立视频工具

按需选择一个扩展。先查看本地模型信息，确认价格后再提交视频生成。

| 产品与使用说明 | 安装 ID | 免费模型说明 |
| --- | --- | --- |
| <img src="extensions/kling/assets/icon.png" width="28" alt=""> [Kling](https://github.com/AceDataCloud/KlingQwenCode/blob/8971d23e186de72d198afb8cbbcd5a6098c47c65/readme/README_zh_Hans.md) | `kling` | `kling_list_models` |
| <img src="extensions/veo/assets/icon.png" width="28" alt=""> [Veo](https://github.com/AceDataCloud/VeoQwenCode/blob/07861206ace0314af3ef5e73ea77bee7356868e4/readme/README_zh_Hans.md) | `veo` | `veo_list_models` |
| <img src="extensions/wan/assets/icon.png" width="28" alt=""> [Wan](https://github.com/AceDataCloud/WanQwenCode/blob/f6ef8175e9ace40d2025846226157d7fbeb13dac/readme/README_zh_Hans.md) | `wan` | `wan_list_models` |

## 搜索、图像编辑和语音

以下 3 项原生扩展通过 `uvx` 启动固定版本的 MCP 包。每个服务可设置独立的应用密钥，详见对应仓库。首次使用命令只读取本地能力说明。显式调用网络搜索、图像生成或编辑、语音合成时按服务计费。

| 服务及源码 | 扩展 ID | 本地首次检查工具 | 工具数 |
| --- | --- | --- | --- |
| <img src="extensions/serp/assets/icon.png" width="28" alt=""> [Google Search](https://github.com/AceDataCloud/SerpQwenCode/tree/ab01b0bbdd1920d00b3aab693d9e203eb1a68e75) | `google-search-by-ace-data-cloud` | `serp_list_search_types` | 6 |
| <img src="extensions/seedream/assets/icon.png" width="28" alt=""> [Seedream](https://github.com/AceDataCloud/SeedreamQwenCode/tree/8ce06723fa88dad66050a8c274fd398300bdfcd3) | `seedream-by-ace-data-cloud` | `seedream_list_models` | 6 |
| <img src="extensions/fish/assets/icon.png" width="28" alt=""> [Fish Audio](https://github.com/AceDataCloud/FishAudioQwenCode/tree/99795fae0704e6aab5e9bd04b7638c951157616b) | `fish-audio-by-ace-data-cloud` | `fish_get_usage_guide` | 4 |

<img src="extensions/acemusic/_assets/icon.png" width="28" alt=""> ACE Music 扩展从 Qwen 进程的环境变量读取服务 Key。使用 Qwen Code 0.28.3 验证了原生安装及本地 MCP 初始化时的请求头。下文较早的五个扩展使用 Qwen 自身保存的敏感设置，适用不同的运行限制。[ACE Music 对应源码版本](https://github.com/AceDataCloud/ACEMusicQwenCode/tree/607eaf57585f6c960152ede947e769ac4c8cfe1f)

**Runtime blocker / 运行阻塞（2026-10-18）:** Qwen 0.25.2 stores the native sensitive setting but does not expand it into MCP HTTP Headers or stdio environment references. Upstream confirmed: https://github.com/QwenLM/qwen-code/issues/14532 . These candidates are not yet ready for real authenticated media calls; install/discovery alone is not success. 原生敏感设置加载修复未发布前，不声称可鉴权调用。


这里是补充搜索来源，不是合集插件，也不是 Qwen 默认官方市场。Suno、Seedance、HappyHorse、GPT Image、Nano Banana 各自独立安装；凭据、权限和服务互不混装。

五项媒体扩展仍为预发行版，具体版本见各自的发布页。在 `/extensions manage` 的 Discover 中选择作者为 Ace Data Cloud 的扩展。

```bash
qwen extensions sources add https://github.com/AceDataCloud/AceDataCloudQwenCode
```

请使用仓库 URL。Qwen Code 0.29.0 可以添加 raw JSON 来源，但无法通过该 raw URL 安装其中的相对路径条目；如之前添加过 raw 来源，请先移除并改用仓库 URL。

- <img src="extensions/suno/_assets/icon.jpg" width="28" alt=""> **Suno**：[SunoQwenCode 中文教程](https://github.com/AceDataCloud/SunoQwenCode/blob/204b5fa4de182034cdbcdbcabe4d1322d198d010/readme/README_zh_Hans.md)，实现 PR https://github.com/AceDataCloud/SunoQwenCode/pull/2。
- <img src="extensions/seedance/_assets/icon.png" width="28" alt=""> **Seedance**：[SeedanceQwenCode 中文教程](https://github.com/AceDataCloud/SeedanceQwenCode/blob/0ef2ab61852f341aaa74b169699c52a8f1f12ee0/readme/README_zh_Hans.md)，实现 PR https://github.com/AceDataCloud/SeedanceQwenCode/pull/2。
- <img src="extensions/happyhorse/_assets/icon.png" width="28" alt=""> **HappyHorse**：[HappyHorseQwenCode 中文教程](https://github.com/AceDataCloud/HappyHorseQwenCode/blob/29b40d70ead7e0e4278bbb63b3fdf6c213bf7844/readme/README_zh_Hans.md)，实现 PR https://github.com/AceDataCloud/HappyHorseQwenCode/pull/2。
- <img src="extensions/gpt-image/_assets/icon.png" width="28" alt=""> **GPT Image**：[GPTImageQwenCode 中文教程](https://github.com/AceDataCloud/GPTImageQwenCode/blob/b4cbfeab4061c669d97fc400fea25d53c8027f8c/readme/README_zh_Hans.md)，实现 PR https://github.com/AceDataCloud/GPTImageQwenCode/pull/3。
- <img src="extensions/nano-banana/_assets/icon.jpg" width="28" alt=""> **Nano Banana**：[NanoBananaQwenCode 中文教程](https://github.com/AceDataCloud/NanoBananaQwenCode/blob/f4ed7441f2ea442201e4c87f20643f29c1879551/readme/README_zh_Hans.md)，实现 PR https://github.com/AceDataCloud/NanoBananaQwenCode/pull/2。

GPT Image 需要 **uv/uvx 与 Python 3.10+**，复用已发布 `mcp-openai-pro==2026.10.19.5 --profile gpt-image`。五项 `gpt_image_*` 工具不暴露通用 OpenAI 或退役 Sora，不回退通用托管 URL；详见固定服务教程。固定版本安装时，请在直接安装命令后添加 `--ref <发布标签>`。

注册/登录 [Applications](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen)，打开 **General application**，复制 API Key，或 Manage Keys → Create 创建独立 Token。核对服务权限、有效期、Allowed APIs、当前余额与价格；待官方修复版核验后，在 Qwen 扩展的 **Ace Data Cloud API Token** 隐藏提示框粘贴真实值；当前仅合成占位值，不写进聊天或命令参数。

![真实应用页取 Key](_assets/tutorial/get-api-key-en.png)

![创建独立 Token](_assets/tutorial/create-api-key-en.png)

图来自 2026-10-07 固定 SunoDify 共用应用页教程，2026-10-18 复用；凭据已遮盖。部分服务旧教程包含 Qwen 历史原图改编，明确不是扩展设置的实拍；新图排队，不造假。

安装免费，模型对话与媒体操作按自己的应用计费。首次生成前选定模型、参数和预算并授权；保存 task_id，原 ID 查询直到终态成功且媒体可用，不因 pending 重新生成，不自动换模型。当前没有本批扩展的 Qwen 付费结果或营收数据。

这些工具扩展不等于内置 LLM 服务商；原生 Ace Provider 仍按 Qwen 官方背书准入另行申请。官方默认目录收录、正常公开安装、业务执行、终态账单、注册/付费分别验收，不能互相替代。

## Midjourney、Qwen Image 与 MiniMax H3

三项服务可独立安装，均通过 `uvx` 启动固定版本的本地 MCP 包；各自的环境变量和密钥设置见对应教程。

| 服务及教程 | 安装 ID | 本地指南工具 | 工具数 |
| --- | --- | --- | --- |
| <img src="extensions/midjourney/assets/icon.png" width="28" alt=""> [Midjourney](https://github.com/AceDataCloud/MidjourneyQwenCode/tree/29cf5ac0825f670513fc564755689e3ced3dbeef) | `midjourney` | `midjourney_list_actions` | 16 |
| <img src="extensions/qwen-image/assets/icon.png" width="28" alt=""> [Qwen Image](https://github.com/AceDataCloud/QwenImageQwenCode/tree/52540475f273f1e6020d9d6bfb388eeba03fb770) | `qwen-image` | `qwen_image_list_models` | 5 |
| <img src="extensions/minimax-h3/assets/icon.png" width="28" alt=""> [MiniMax H3](https://github.com/AceDataCloud/MinimaxQwenCode/tree/6e53b4cc7efe862a809a1423f2d31fc9fee427e2) | `minimax-h3` | `minimax_list_models` | 10 |

Midjourney 目前不在 Ace Data Cloud 公开服务目录中，需要账号已有服务权限。MiniMax 删除任务前须确认任务 ID 并取得明确同意。

## 凭据存储与已验证平台边界

**使用上述五项依赖宿主敏感设置的扩展时，真实 Token 使用须等待包含[修复 #14544](https://github.com/QwenLM/qwen-code/pull/14544) 的官方 Qwen 版本发布并复验。** 0.25.2 只是安装基线，不是鉴权已修复版本；目前没有已核验的修复发行版。

[历史 fork 验证](https://github.com/AceDataCloud/qwen-code/actions/runs/39109190158)对较早修复候选构建 core，通过真实密钥存储、扩展加载器和 MCP transport 向 localhost 初始化，没有强制切换存储后端：

| 环境 | 实际选择的后端 | 验证结果 |
|---|---|---|
| Windows Server2022 x64，Node22.23.3 | keytar 系统凭据存储（`keychain`） | 26 项通过，含保存设置→Header→localhost 初始化；仅覆盖该托管会话，不覆盖所有用户权限/锁定状态。 |
| Linux x64，Node22.23.3 | Qwen 正常选择的 `encrypted_file` 加密文件后备 | 25 项通过；runner 系统 Secret Service 不可用，不能声称 Linux Keychain 已验。 |
| macOS arm64，Node22.23.3 | 真实系统 Keychain；修复补验26项通过 | 原matrix在工作区路径别名处失败；[定向修复验证](https://github.com/AceDataCloud/qwen-code/actions/runs/39120588598)统一物理目录身份后，user/workspace/未信任目录Header握手及故障处理通过。该候选并非官方发行版；当前 head 请见上游 PR，旧matrix失败保留。 |

本轮 Windows/Linux 补验构建 core 并使用真实存储/加载器/transport，不等于这两个平台完整交互 CLI 或已发布版本验收；既有 macOS 源码构建 CLI 证据单列。

安装器在 `.qwen-extension-settings.json` 记录后端，不需复制或展示密钥 bundle。系统后端不可用时，Qwen 原有机制可以选择加密文件，它不是明文 Token 后备。安装后既定存储缺失/不可读应视为故障，不能静默换凭据；修复候选会保留管理入口、禁用 MCP。应先核查存储可用性并重试/重载，不因临时锁定或后端不可用就卸载；确认设置缺失/损坏后先备份可恢复设置，再考虑重装。重装可能保留既有 workspace override，需要时通过隐藏输入核查/轮换相应 scope。不要全局导出 Token、强制换后端、写入 manifest/参数，或解锁 Keychain/修改 OS 权限来绕过候选阻塞。
