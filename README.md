# Claude Code Command Wiki

An unofficial, interactive visual guide to Claude Code commands. Pick a command and watch what it does to your session, compare it with its neighbors, or answer a few questions to find the right one.

**Unofficial, not affiliated with Anthropic.** Command behavior follows the [Claude Code commands reference](https://code.claude.com/docs/en/commands). Last checked against the docs: December 2026.

## Run it locally

It's one static HTML file with no build step. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

## Editing content

All commands live in the `CATS` array near the bottom of `index.html`. Each command has:

- `tag`, `title`, `blurb`: the card text
- `row`: the comparison table cells
- `when`, `not`, `tip`: the guidance beside the diagram
- `steps`: `[caption, [terminal lines]]` pairs. Terminal lines start with `> ` (prompt), `$ ` (shell), `! ` (highlight) or `~ ` (status).
- `d`: the diagram, built with small helpers (`H` line, `P` path, `N` node, `T` label, `B` bubble, `R` box). `{s:n}` shows an element from step `n`; `{h:n}` hides it from step `n`.
- each category's `tree`: the "Which one do I need?" questions

## Contributing

Claude Code changes quickly. If a command's behavior changed, open an issue or a pull request with a link to the docs page that shows it.
