# README install / upgrade / uninstall blocks

Templates for the lifecycle blocks in your plugin's README. Replace `<plugin-name>`, `<marketplace-name>`, `<github-user>`, `<plugin-display-name>`, and the parenthetical descriptions of what setup does.

## Canonical order under `## Quick Start`

All install-related content lives under a single `## Quick Start` heading. Inside it, use this order — each block is a `<details>` except the prereqs admonition:

1. **"Before you start" admonition** (blockquote — if the plugin has prereqs like account type, connector, or Python deps)
2. **Marketplace install** `<details>` (primary path — also includes the Update dance inside it)
3. **Uninstall** `<details>` (second so it's discoverable from the primary path, not buried at the end)
4. **Local / development clone** `<details>`
5. **Manual install** `<details>`
6. **Plugin-specific extras** `<details>` — one per concern (OAuth setup, external account linking, label sync, etc.)

The "Before you start" admonition and the Marketplace install block are the only pieces most readers see. Everything else is collapsed by default.

## "Before you start" admonition

Optional but recommended. Place as a blockquote at the very top of `## Quick Start`, before the first `<details>`. Only include the prereqs a reader needs to know **before** they try `/plugin marketplace add` — not every requirement (those live in `## Requirements` further down).

```markdown
> **Before you start:** this plugin uses <specific prereq that would cause install to fail or the feature to not work>. You need to <specific action the user must already have done>. Raw `<alternative config>` won't work — see [Requirements](#requirements).
```

Good candidates: Claude.ai connector auth (email-sweep uses the Gmail connector), Chrome DevTools MCP requirement, OAuth client pre-setup, specific Python version, etc.

## Marketplace install block (Quick Start, primary path)

Place as the first `<details>` under `## Quick Start`. This is the block ~90% of readers act on.

```markdown
<details>
<summary><b>Claude Code — Marketplace (recommended)</b></summary>

\```
/plugin marketplace add <github-user>/<plugin-name>
/plugin install <plugin-name>@<marketplace-name>
/reload-plugins
/<plugin-name>:init
\```

The first two add the marketplace and install the plugin; the third reloads the current session so the new commands are callable without restarting Claude Code; the fourth runs first-run setup (<one-line summary of what setup does>). `/<plugin-name>:init` is idempotent — re-running it only fixes what's missing.

To pull a newer version later: **uninstall first then reinstall** (Claude Code's `/plugin install` skips already-installed plugins, so a vanilla rerun won't pick up upstream changes):

\```
/plugin marketplace update <marketplace-name>
/plugin uninstall <plugin-name>@<marketplace-name>
/plugin install <plugin-name>@<marketplace-name>
/reload-plugins
/<plugin-name>:init
\```

> **SSH errors?** The marketplace clones repos via SSH. If you don't have SSH keys set up on GitHub, either [add your SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) or switch to HTTPS for fetches only:
> \```bash
> git config --global url."https://github.com/".insteadOf "git@github.com:"
> \```

</details>
```

## Uninstall block

Place as the second `<details>` under `## Quick Start`, right after Marketplace install. Placing it here (rather than at the end) makes it discoverable from the same part of the page as install — most readers who want to uninstall look near the install instructions, not at the bottom.

```markdown
<details>
<summary><b>Uninstall</b></summary>

Three steps. The first cleans up the user-level shims init created; the next two remove the plugin and marketplace.

\```
/<plugin-name>:init --remove
/plugin uninstall <plugin-name>@<marketplace-name>
/plugin marketplace remove <marketplace-name>
\```

**`--remove` removes** (only if they exist and point at `<plugin-name>` paths):

- `<symlink-1>` (description, e.g., "the CLI on PATH")
- `<symlink-2>` (description)

**`--remove` does NOT touch** (manage these yourself if you want full cleanup):

- `<sensitive-path-1>` — <description, e.g., "OAuth client (sensitive; keeping it means no new Cloud Console setup if you reinstall)">
- `<sensitive-path-2>` — <description>
- `~/.claude/settings.json` — has `<plugin-name>` permissions from `--init` Gate K

For full cleanup, manually:

\```bash
rm -rf <sensitive-paths>
# Edit ~/.claude/settings.json to remove the <plugin-name> permissions block (back up first)
# Delete unwanted external state (e.g., Gmail labels, GitHub stars, etc.)
\```

</details>
```

## Local / development clone block

For users who want to edit the plugin in place. Optional but recommended — useful for development.

```markdown
<details>
<summary><b>Claude Code — Local / development clone</b></summary>

Useful if you want to edit the plugin in place and see changes without reinstalling.

\```bash
git clone https://github.com/<github-user>/<plugin-name>.git ~/code/<plugin-name>
claude --plugin-dir ~/code/<plugin-name>
\```

</details>
```

## Manual install block

For users not using the plugin marketplace. This block documents the `ln -sf` pattern setup automates.

```markdown
<details>
<summary><b>Manual install (no plugin marketplace)</b></summary>

Bolt-on to an existing Claude Code config without the marketplace:

\```bash
git clone https://github.com/<github-user>/<plugin-name>.git ~/<plugin-name>
cd ~/<plugin-name>

# Skill(s) — symlink each skill directory
mkdir -p ~/.claude/skills
ln -sf "$PWD/skills/<skill-1>" ~/.claude/skills/<skill-1>
# repeat for each skill

# Agent(s) — symlink each agent file
mkdir -p ~/.claude/agents
ln -sf "$PWD/agents/<agent-1>.md" ~/.claude/agents/<agent-1>.md
# repeat for each agent

# Slash command(s)
mkdir -p ~/.claude/commands
ln -sf "$PWD/commands/<command-1>.md" ~/.claude/commands/<command-1>.md
# repeat for each command (skip /init — it stays namespaced)

# CLI binaries (if any)
mkdir -p ~/.local/bin
ln -sf "$PWD/scripts/<cli>.py" ~/.local/bin/<cli>
chmod +x "$PWD/scripts/<cli>.py"
\```

If your plugin needs Claude Code permissions (`settings.json` entries), include the `jq` merge command from the plugin's `settings.fragment.json`:

\```bash
cp ~/.claude/settings.json ~/.claude/settings.json.bak
jq -s '
  (.[0].permissions.allow // []) as $a
  | (.[1].permissions.allow // []) as $b
  | .[0] * .[1]
  | .permissions.allow = ($a + $b | unique)
' ~/.claude/settings.json settings.fragment.json \
  > /tmp/settings.json && mv /tmp/settings.json ~/.claude/settings.json
\```

(The naive `jq '.[0] * .[1]'` form replaces arrays rather than concatenating them, which silently drops any existing `permissions.allow` entries. The form above concatenates and dedupes.)

</details>
```

## Plugin-specific extras blocks

For plugins that need additional one-time setup beyond what `:init` automates — OAuth client creation, external account linking, label sync, CA cert installation, etc. — add one `<details>` per concern at the end of `## Quick Start`, after Manual install. email-sweep's OAuth setup block is a canonical example.

```markdown
<details>
<summary><b><Concern name> setup (required once, any install method)</b></summary>

<One-sentence purpose — why this step exists and when it's needed.>

1. <Step 1 — link out to any external console/docs>.
2. <Step 2 — often involves creating a credential file>.
3. <Step 3 — where to place the credential + optional env var override>:
   \```bash
   mkdir -p ~/.config/<plugin-name>
   mv ~/Downloads/<credential>.json ~/.config/<plugin-name>/<credential>.json
   \```
4. <Step 4 — run the auth flow or sync command the plugin ships>:
   \```bash
   <plugin-cli> auth
   \```

</details>
```

Only add a block here if the step is **universal** (applies to all install methods). Install-method-specific quirks belong inside the relevant install block's `<details>`.

## Two-ways-to-invoke note (optional)

If your plugin has a short-form alias (a user-level command symlink at `~/.claude/commands/<plugin-name>.md` → the plugin's primary command), document the dual invocation. **Place this as a blockquote inside the Marketplace install `<details>` block**, after the install sequence — not as a separate top-level section. That's where readers see it when they're forming their mental model of how to invoke the plugin.

```markdown
> **Two ways to invoke <primary-command>.** `/<plugin-name>:<command>` is the plugin-namespaced form (always available after install). `/<plugin-name>` is the short form — during `/<plugin-name>:init`, a user-level symlink is installed at `~/.claude/commands/<plugin-name>.md` → the plugin's `commands/<command>.md`, so both resolve to the same file with no drift. (Init itself stays namespaced — `/<plugin-name>:init` only — because Claude Code has a built-in `/init` command for CLAUDE.md initialization that the short form would collide with.)
```

## Reference implementations

- [`email-sweep`'s README](https://github.com/jasonjgarcia24/email-sweep/blob/main/README.md) — full canonical layout: Before-you-start admonition, Marketplace install (with Update dance inside), Uninstall, Local/dev clone, Manual install, and an OAuth setup extras block.
- [`claude-dev-team`'s README](https://github.com/jasonjgarcia24/claude-dev-team/blob/main/README.md) — minimal variant: Before-you-start, Marketplace install (with Update dance inside), Uninstall, Local/dev clone, Manual install. No plugin-specific extras block (no OAuth, no external services).
