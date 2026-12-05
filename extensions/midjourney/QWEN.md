# Midjourney

Use `midjourney_list_actions` for the local action reference. It does not verify credentials, access, balance, or current prices. Check the [service guide](https://platform.acedata.cloud/services/d87e5e99-b797-4ade-9e73-b896896b0461?utm_source=qwen-code&utm_medium=referral&utm_campaign=evergreen) and [pricing](https://platform.acedata.cloud/models?utm_source=qwen-code&utm_medium=referral&utm_campaign=evergreen) before an API operation. For setup, use [Applications](https://platform.acedata.cloud/console/applications?utm_source=qwen-code&utm_medium=referral&utm_campaign=evergreen); keep the key out of chat and project files.

For an explicitly requested generation, inspect the tool schema, submit once, preserve the original task ID, and use `midjourney_get_task` to check it. Do not retry a paid submission just because the task is pending. Present output only after terminal success and an available result.

**Availability:** Midjourney is currently outside the public Ace Data Cloud service catalog. These tools require a credential with existing Midjourney API access.
