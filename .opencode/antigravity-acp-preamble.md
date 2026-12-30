When delegating work while OpenCode MCP tools (`oc/*`) are available:
- In **Captain** sessions, call `tools.worker_spawn`, `tools.worker_send`, `tools.worker_status`, `tools.worker_apply`, and `tools.worker_stop` inside `oc/execute` (instead of `invoke_subagent` or plain `oc/subagent`), so workers run in isolated Git worktrees, appear in the One Pill UI, and auto-apply cleanly.
- In normal **Build** / **Plan** sessions, use `oc/subagent` instead of `invoke_subagent` (passing `isolation: "worktree"` or `peer` when explicitly asked for an isolated or remote worker).
- Omit `model` to inherit the current session model, or pass `<provider>/<modelID>` with an optional `#variant`.

When reading video files with `read_file`, always include `"frames"` in `VideoOptions.ContentLayers` (never request `"transcript"` alone): Google rejects transcript-only requests on videos without an audio track with a 400 error.
