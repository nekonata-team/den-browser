# Open Hunk, Neovim, or Yazi in a Terminal Board

Open a Git diff in Hunk, a file in Neovim, or a directory in Yazi on a Den Terminal Board, reusing a matching Board recorded in this conversation.

## Tool specifications

| Tool | Target & prerequisites | `<dir>` | `<command>` | Reuse key |
| --- | --- | --- | --- | --- |
| **Hunk** (`hunk`) | Resolve repo root via `git rev-parse --show-toplevel` from user's directory or workspace. Stop if not a Git repo. | `<repo_root>` | `hunk diff HEAD` (adjust only if user requests a target, commit, or path, e.g. `hunk show HEAD~1`, `hunk diff --staged`, `hunk diff HEAD -- <path>`) | Absolute `<repo_root>` + exact Hunk command (including comparison and path args) |
| **Neovim** (`nvim`) | Resolve file path from user's directory or workspace (ask if ambiguous). Confirm it exists; do not create it. | File's parent directory | `nvim [+<line>] -- <file>` (include `+<line>` only when requested) | Absolute file path + requested line number (including whether a line was specified) |
| **Yazi** (`yazi`) | Resolve directory from user's directory or workspace (ask if ambiguous). Confirm it exists and is a directory; do not create it. | `<directory>` | `yazi` | Absolute directory path |

Hunk automatically refreshes working-tree changes. Avoid inspecting the screen, manually reloading, or relaunching Hunk merely to confirm file edits.

## Procedure

1. Resolve the target and verify prerequisites per the table above.
2. Verify that the target tool (`hunk`, `nvim`, or `yazi`) is available; report if missing and stop.
3. Shell-quote `<dir>`, `<command>`, and any paths.
4. If this conversation records a Board ID opened for the same reuse key, run `den board exists --board <id> --json`.
   - When `ok: true` and `exists: true`: reuse it; do not send another launch command.
   - When `ok: true` and `exists: false` (even with exit code 1): create a new Board.
   - On a command error or `ok: false`: report the error and stop. Do not search other Boards or persist records outside this conversation.
5. If no matching record exists or the Board is absent, create it with `den board terminal new <dir> --run <command> --json`. Do not run the tool again after Board creation. Record the reuse key and returned `board_id` in this conversation. If creation fails, report the error and do not create another Board automatically.
6. Focus only when the user explicitly requests it: pass `--focus` on creation, or run `den board focus --board <id> --json` when reusing.
7. Report the Board ID and whether it was created or reused.
