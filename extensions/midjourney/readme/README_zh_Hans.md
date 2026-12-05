# Midjourney

<img src="../assets/icon.png" width="72" alt="Midjourney">

[English](../README.md)

通过 Ace Data Cloud 使用 Midjourney 生成或编辑图片、创建视频，并查询原任务。扩展由 Ace Data Cloud 维护，需要 Qwen Code、Python 3.10 或更高版本及 [uv](https://docs.astral.sh/uv/)。

**服务范围：** Midjourney 目前不在 Ace Data Cloud 公开服务目录中；使用前需要账号已有 Midjourney API 权限。

```sh
qwen extensions install https://github.com/AceDataCloud/MidjourneyQwenCode
```

在[应用管理](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen)获取具有该服务权限的密钥，并在启动 Qwen Code 的环境设置 `ACEDATACLOUD_MIDJOURNEY_TOKEN`。密钥会传给该 MCP 子进程；不要写进聊天或项目文件。

先用 `/midjourney-guide` 查看包内动作参考；这不能验证密钥、权限、余额或当前价格。调用 API 前查看[当前价格](https://platform.acedata.cloud/models?utm_source=github&utm_medium=referral&utm_campaign=evergreen)和[服务指南](https://platform.acedata.cloud/services/d87e5e99-b797-4ade-9e73-b896896b0461?utm_source=github&utm_medium=referral&utm_campaign=evergreen)，实际操作可能消耗额度。

异步请求提交后保存返回的任务 ID，用 `midjourney_get_task` 查询同一个任务；等待期间不要重新生成。确认任务成功且输出可用后再展示结果。

可用工具：`midjourney_describe`, `midjourney_edit`, `midjourney_imagine`, `midjourney_transform`, `midjourney_blend`, `midjourney_with_reference`, `midjourney_list_actions`, `midjourney_get_prompt_guide`, `midjourney_list_transform_actions`, `midjourney_get_seed`, `midjourney_shorten`, `midjourney_get_task`, `midjourney_get_tasks_batch`, `midjourney_translate`, `midjourney_generate_video`, `midjourney_extend_video`。扩展固定使用 [mcp-midjourney 2026.12.3.0](https://pypi.org/project/mcp-midjourney/2026.12.3.0/)。
