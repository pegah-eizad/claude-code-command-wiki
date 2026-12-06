# Claude Code Command Wiki

An unofficial, interactive visual guide to Claude Code commands. Pick a command and watch what it does to your session, compare it with its neighbors, or answer a few questions to find the right one.

**Unofficial, not affiliated with Anthropic.** Command behavior follows the [Claude Code commands reference](https://code.claude.com/docs/en/commands). Last checked against the docs: December 2026.

## What's inside

Six tabs:

1. **Bigger work:** `/plan`, `/goal`, `/advisor`, `/deep-research`
2. **Context and guardrails:** `/context`, `/usage`, `/insights`, `/compact`, `/clear`, `/rewind`, `/memory`, `/permissions`
3. **Parallel:** `/btw`, `/subtask`, `/branch`, `/fork`, `/batch`, `/background`
4. **Verify:** tests, `/verify`, `/claude-in-chrome`, computer use, `/code-review`, `/security-review`
5. **Automate and share:** `/loop`, `/schedule`, `/ship`, `/autofix-pr`, `/remote-control`, `/teleport`
6. **Where rules live:** `CLAUDE.md`, `CLAUDE.local.md`, `~/.claude/CLAUDE.md`, `.claude/rules/`, path-scoped rules, nested `CLAUDE.md`, skills, hooks

Each command has an animated diagram you can step through, an illustrative terminal session, when to use it and when not to, a comparison table, and a picker.

## Run it locally

It's one static HTML file with no build step. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

## Publish on GitHub Pages

1. Push this folder to a public GitHub repository.
2. In the repository, go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and the `/ (root)` folder, and save.
4. The site appears at `https://pegah-eizad.github.io/claude-code-command-wiki/` within a few minutes.

Live site: https://pegah-eizad.github.io/claude-code-command-wiki/

If you fork this, update the `og:image` URL in `index.html` so link previews point at your copy.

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
