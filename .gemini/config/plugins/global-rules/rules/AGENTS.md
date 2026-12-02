# Global rules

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
