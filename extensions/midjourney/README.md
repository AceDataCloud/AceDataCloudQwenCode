# Midjourney

<img src="assets/icon.png" width="72" alt="Midjourney">

[简体中文](readme/README_zh_Hans.md)

Create and edit images or create videos with Midjourney through Ace Data Cloud, and retrieve the original task. Maintained by Ace Data Cloud for its API customers. The extension requires Qwen Code, Python 3.10 or later, and [uv](https://docs.astral.sh/uv/).

**Availability:** Midjourney is currently outside the public Ace Data Cloud service catalog. These tools require a credential with existing Midjourney API access.

## Install

```sh
qwen extensions install https://github.com/AceDataCloud/MidjourneyQwenCode
```

Open [Applications](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen) to obtain a key with access to this service. Set it as `ACEDATACLOUD_MIDJOURNEY_TOKEN` in the environment that starts Qwen Code; the extension supplies it to the MCP subprocess. Keep the key out of prompts and project files.

## First use

Run `/midjourney-guide` to read the installed package's local action reference. This does not verify the key, service access, balance, or current pricing. Check [current pricing](https://platform.acedata.cloud/models?utm_source=github&utm_medium=referral&utm_campaign=evergreen) and the [service guide](https://platform.acedata.cloud/services/d87e5e99-b797-4ade-9e73-b896896b0461?utm_source=github&utm_medium=referral&utm_campaign=evergreen) before requesting an API operation. Operations may consume credits.

For an asynchronous request, keep its returned task ID and use `midjourney_get_task` to check that same task. A pending task is not a reason to submit a new generation. Show a result only after the task succeeds and its output is available.

## Tools

`midjourney_describe`, `midjourney_edit`, `midjourney_imagine`, `midjourney_transform`, `midjourney_blend`, `midjourney_with_reference`, `midjourney_list_actions`, `midjourney_get_prompt_guide`, `midjourney_list_transform_actions`, `midjourney_get_seed`, `midjourney_shorten`, `midjourney_get_task`, `midjourney_get_tasks_batch`, `midjourney_translate`, `midjourney_generate_video`, `midjourney_extend_video`.

The extension runs [mcp-midjourney 2026.12.3.0](https://pypi.org/project/mcp-midjourney/2026.12.3.0/) over stdio.
