# Wan

<img src="assets/icon.png" width="72" alt="Wan">

[简体中文](readme/README_zh_Hans.md)

Create Wan videos from a prompt or reference image, inspect model options, and retrieve results using the original task ID. Maintained by Ace Data Cloud for its API customers. The extension requires Qwen Code, Python 3.10 or later, and [uv](https://docs.astral.sh/uv/).

## Install

```sh
qwen extensions install https://github.com/AceDataCloud/WanQwenCode
```

Open [Applications](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen) to create a Wan service token. Configure it as `ACEDATACLOUD_WAN_TOKEN` in the environment that starts Qwen Code. The extension supplies it to the Wan MCP subprocess. Keep your token out of prompts and project files.

## First use

Run `/wan:first-use` to read the installed package's built-in model information. Generation uses credits. Check [current pricing](https://platform.acedata.cloud/models?utm_source=github&utm_medium=referral&utm_campaign=evergreen) before providing a prompt or reference image. Use `wan_get_task` on the original task ID to retrieve a result.

The extension uses [mcp-wan 2026.11.28.0](https://pypi.org/project/mcp-wan/2026.11.28.0/) over stdio. It exposes model, action, and resolution discovery, text and reference-image generation, and single- and multi-task lookup.
