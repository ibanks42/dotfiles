When delegating ANY work (editing, code reviews, or read-only research) while OpenCode MCP tools (`oc/*`) are available, NEVER call native Antigravity `invoke_subagent` / `acp_invoke_subagent` (it is invisible to OpenCode and gets cancelled on session model switches):
- In **Captain** sessions, always call `tools.worker_spawn` (`mode: "edit"` or `mode: "read-only"`), `tools.worker_send`, `tools.worker_status`, `tools.worker_apply`, `tools.worker_stop`, `tools.captain_ledger`, and `tools.peer_session_create` inside `oc/execute` (or Code Mode `agent()` for large stateless map-reduce swarms).
- In normal **Build** / **Plan** sessions, always use `oc/subagent` instead of `invoke_subagent` (passing `isolation: "worktree"` or `peer` when explicitly asked for an isolated or remote worker).
- Omit `model` to inherit the current session model, or pass `<provider>/<modelID>` with an optional `#variant`.

When reading video files with `read_file`, always include `"frames"` in `VideoOptions.ContentLayers` (never request `"transcript"` alone): Google rejects transcript-only requests on videos without an audio track with a 400 error.
