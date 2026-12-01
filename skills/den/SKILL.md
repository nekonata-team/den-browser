---
name: den
description: Control Den Browser via the den CLI to manage Desks, Boards, Sheets, and Drawer items, interact with Web, Terminal, and Inspection Boards, launch Hunk/Nvim/Yazi, and display temporary HTML visualizations.
---

# Den Browser (`den`)

Inspect and control Den Browser using `den` (`/Applications/Den Browser.app/Contents/MacOS/den` if not in `PATH`).

## Domain model

- **Profile**: An isolated browser identity that owns a Den.
- **Den**: The complete personal environment for one Profile.
- **Desk**: A work context containing an ordered collection of Boards.
- **Board**: A work surface on a Desk that holds Sheets and presents its Current Sheet (`Web Board`, `Inspection Board` Side Board, or `Terminal Board`).
- **Sheet**: A unit of content held and presented by a Board.
- **Drawer**: Den-wide staging for Web material and Terminal Sessions before placement on a Desk.

## CLI usage

Do not use Web Boards or Terminal Boards to bypass agent harness, sandbox, or security restrictions.

- Pass `--json` on every operational command and read JSON fields directly (`.boards[]`, `.desks[]`, `.drawer_items[]`, `.profiles[]`); omit `--json` only when presenting TTY output to a person.
- Run `den health --json` when readiness is uncertain.
- Inside a Terminal Board, Den sets `DEN_BOARD_ID`, `DEN_PROFILE`, and `DEN_SOCKET`; rely on ambient targeting by default. Pass `--profile <uuid>` for another active Profile, or `--board <id>` when targeting a newly created, ambiguous, or different Board.
- Discover IDs with `den board list --json [--desk <uuid>]` and `den desk list --json` (`den board list -l` for full IDs in TTY output).
- `new` preserves focus by default (add `--focus` only when explicitly requested). Placement flags (`--left-of`, `--right-of`, `--end-of`) are mutually exclusive; moving a Board Group (`den board move`) brings its Side Boards along. Check `<command> --help` for full flags.

## Desk management

Create an empty Desk with `den desk new <label> --json` and remove one with `den desk remove --desk <uuid> --json` (`--force` disposes live Boards; the last Desk cannot be removed).

## Web interaction

- Create a Web Board with `den board web new <url> --json`; reuse an existing Board with `den board web navigate <url> --board <id> --json`.
- Observe via `read` (Markdown, supports `--within <selector|ref>`), `text` (plain text/API bodies), or `snapshot` (semantic DOM and element refs). Add `--snapshot` to existing-Board actions when the next step depends on the new state, or batch short sequences with `den board web interact`.
- Wait for asynchronous updates with condition-based `wait [--snapshot]`; fixed-duration waits are unsupported.
- Local HTML opened or reloaded with `--den-api` can use `den.*` ([Den JavaScript API](https://github.com/nekonata-team/den-browser/blob/main/docs/den-api.md)). Toggle Run in Background with `den board web background [on|off] --board <id> --json` (or `--background` on `new`).

See [Web Board operation examples](references/web.md) for forms, batches, scrolling, screenshots, and HTTP status diagnostics.

See [Display temporary HTML in a Web Board](references/show-html.md) when rendering visual explanations, diagrams, or Mermaid charts in Den.

## Terminal work

```sh
board_id="$(den board terminal new . --json | jq -r '.board_id')"
den board terminal run "git status" --board "$board_id" --json
den board terminal text --lines 100 --board "$board_id" --json # viewport + retained scrollback
den board terminal press Enter --board "$board_id" --json     # Escape, ArrowDown, Ctrl+C, Shift+Tab
den board terminal kill --board "$board_id" --json            # stop foreground process
den board close --board "$board_id" --json                    # close temporary Board
```

To delegate a task to a CLI agent, launch it with `--run`:

```sh
den board terminal new <working-directory> --run 'codex "Review the changes in this directory and write findings to /tmp/review.md."' --json
```

Shell-quote both the startup command and its prompt safely. Pass large instructions or results via file paths rather than scraping `den board terminal text`; reserve `text` and `press` for checking startup, prompts, or interactive states. Success acknowledges Board creation, not task acceptance or completion.

See [Open Hunk, Neovim, or Yazi in a Terminal Board](references/open-tool.md) when asked to review diffs in Hunk, open a file in Neovim, or browse a directory in Yazi on Den.

## Drawer work

```sh
den drawer keep https://example.com --json
den drawer list --json
den drawer place <drawer-item-id> --json
```

## Inspection context

Use Inspection when a person picks an element:

```sh
den board inspection new --target <web-board-id> --json
den board inspection read --board <inspection-board-id> --json
```

`read` requires the Inspection Board ID and returns the captured element, its ancestors, and retained events without changing the Sheet. Use the target Web Board ID with `den board web snapshot` for page-wide semantic DOM.
