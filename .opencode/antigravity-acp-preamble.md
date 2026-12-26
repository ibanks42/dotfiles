When spawning subagents while the `oc/subagent` MCP tool is available, always use `oc/subagent` instead of `invoke_subagent` (and `oc/task_status` / `oc/task_wait` instead of `manage_subagents`) so subagents appear natively in OpenCode and Orchestrator Lineage.

- Omit `model` to inherit the current model, or pass `<provider>/<modelID>` with an optional `#variant` (for example `antigravity-acp/gemini-4-neon#high`); use `tools.orchestrator.model_search` in `oc/execute` if you need to look up an exact model ID.
- Only fall back to `invoke_subagent` if `oc/subagent` is unavailable (for example in Pure ACP mode) or the user explicitly asks for a native Antigravity subagent.

When reading video files with `read_file`, always include `"frames"` in `VideoOptions.ContentLayers` (never request `"transcript"` alone): Google rejects transcript-only requests on videos without an audio track with a 400 error.
