# Wan

<img src="../assets/icon.png" width="72" alt="Wan">

[English](../README.md)

在 Qwen Code 中用文字或参考图发起 Wan 视频请求，并用同一个任务 ID 查询结果。扩展由 Ace Data Cloud 维护，需要 Qwen Code、Python 3.10 或更高版本及 [uv](https://docs.astral.sh/uv/)。

```sh
qwen extensions install https://github.com/AceDataCloud/WanQwenCode
```

在[应用管理](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen)获取服务专用密钥，并在启动客户端的环境设置 `ACEDATACLOUD_WAN_TOKEN`。这项设置将传给 Wan MCP 子进程，请保存在私有环境中。

先用 `/wan:first-use` 查看本地模型。需要生成时选文字或图片入口，核对[当前价格](https://platform.acedata.cloud/models?utm_source=github&utm_medium=referral&utm_campaign=evergreen)。用 `wan_get_task` 查询提交返回的原任务 ID。扩展固定使用 [mcp-wan 2026.11.28.0](https://pypi.org/project/mcp-wan/2026.11.28.0/)。
