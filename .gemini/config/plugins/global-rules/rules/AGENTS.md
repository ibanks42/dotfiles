# Global Rules

## Testing discipline (strict)

- **NEVER run a full test suite or full verification gate until all tickets/tasks in the current phase are completed.**
- While implementing individual tickets, fixes, or packages, restrict yourself strictly to testing only the specific package, module, or test file(s) you changed.
- Do not run full-repo test suites, full app test suites, full linters/gates, or repeated full regression sweeps between incremental edits or individual review fixes. Save the full gate for one final pass once all changes in the phase are in.

## Machine resources

- Before starting a heavy job (build, test run, benchmark, app or GPU run), check free memory and what else is running on that machine. If it doesn't fit, wait or use another machine.
- Run one heavy job per machine at a time. On Linux, run it under a memory limit (`systemd-run --user --scope -p MemoryMax=...`).

## Files

- Put large scratch files in `~/.cache/claude-tmp`, not `/tmp`, which is RAM on some machines. Delete what you created when you're done.
- Rust: use the default `target/`. Don't pass `--target-dir` or set `CARGO_TARGET_DIR`.

## Spelling

- Use American spelling everywhere: replies, code, comments, commit messages, docs (color, behavior, optimize, analyze, canceled, license as noun and verb). Never British spelling.

## Punctuation

- NEVER use emdashes (Unicode U+2014). Rewrite sentences using commas, colons, parentheses, periods, or hyphens instead. This applies everywhere: replies, UI copy, code comments, commit messages, and documentation.

## Describe what code does, not what it doesn't

Don't list absent features, dependencies, or mechanisms ("no X, Y, or Z", "without A or B", "doesn't require X or Y"). Mention an absence only if a reader would reasonably expect the thing to exist AND its absence changes how they use or maintain the code. If one absence matters, state that one plainly. Don't pad lists to three items. Say what the code does in concrete terms (inputs, outputs, why it exists). Don't replace a list of absences with a label ("pure", "simple", "lightweight") or a reassurance ("unchanged", "safe", "no impact").

Bad:
  Package `transport` (in `desktop/`) handles RC2FX control over USB 1
  for the desktop app. It runs in-process with no background listener,
  external helper, or network sockets.
Good:
  Package `transport` (in `desktop/`) handles RC2FX control over USB 1
  for the desktop app, in-process.

Bad:
  The config loader reads `settings.toml` at startup. No environment
  variables, remote config, or hot reloading.
Good:
  The config loader reads `settings.toml` once at startup. Restart the
  app to pick up changes.
  (Only the lack of hot reload affects the reader, so state it as
  what they need to do.)

Bad:
  This is a pure function with no side effects, no I/O, and no global
  state.
Good:
  Converts a fader position (0–1) to gain in dB using the RC2FX taper
  curve.

Bad:
  The cache is a simple in-memory map. It doesn't use Redis, doesn't
  persist to disk, and doesn't share across processes.
Good:
  Caches decoded channel names by channel ID so the mixer view doesn't
  re-query the device on every redraw.

Bad:
  Fixed the bug without changing the public API, adding dependencies,
  or touching unrelated files.
Good:
  Fix off-by-one in `parse_frame` that dropped the last byte of each
  USB packet.
