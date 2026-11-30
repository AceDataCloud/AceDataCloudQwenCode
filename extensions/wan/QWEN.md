# Wan

Use `wan_list_models`, `wan_list_actions`, and `wan_list_resolutions` to check the local reference. For a requested generation, select `wan_generate_video` for text or `wan_generate_video_from_image` for a supported image. Check the input schema, keep the original task ID, and query it with `wan_get_task`. When credentials are missing, direct the user to [Applications](https://platform.acedata.cloud/console/applications?utm_source=qwen-code&utm_medium=referral&utm_campaign=evergreen). Generation uses credits. Review [current prices](https://platform.acedata.cloud/models?utm_source=qwen-code&utm_medium=referral&utm_campaign=evergreen).

先查模型、动作和分辨率，提交生成后保存原任务 ID。密钥通过 `ACEDATACLOUD_WAN_TOKEN` 设置。
