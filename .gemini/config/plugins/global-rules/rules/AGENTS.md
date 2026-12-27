# Global Rules

## Testing discipline (strict)

- **NEVER run a full test suite or full verification gate until all tickets/tasks in the current phase are completed.**
- While implementing individual tickets, fixes, or packages, restrict yourself strictly to testing only the specific package, module, or test file(s) you changed.
- Do not run full-repo test suites, full app test suites, full linters/gates, or repeated full regression sweeps between incremental edits or individual review fixes. Save the full gate for one final pass once all changes in the phase are in.
