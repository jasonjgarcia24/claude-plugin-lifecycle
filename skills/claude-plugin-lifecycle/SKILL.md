---
name: claude-plugin-lifecycle
description: Pattern for creating Claude Code plugins with a canonical install / init / `--remove` lifecycle. Use when authoring a new Claude Code plugin (or refactoring an existing one) that needs first-run setup — CLI symlinks, OAuth flows, settings.json permission merges, label/data sync, user-level shim symlinks — and you want install / upgrade / uninstall to match the lived-in patterns from `email-sweep` and `claude-dev-team`. Covers the plugin.json + marketplace.json shape, the `/<plugin>:init` slash command (Setup + Cleanup modes), the README install / upgrade / uninstall blocks, the 8 design rules (foreign-target safety, never-auto-touch-sensitive-state, etc.), and the common gotchas (`/plugin install` skips already-installed; `/reload-plugins` is required after install). Do NOT use for pure read-only plugins that need no setup beyond `/plugin install` — they don't need a `:init` command and the lifecycle collapses to the standard install dance.
---

# Claude Plugin Lifecycle

The canonical lifecycle pattern for Claude Code plugins that require first-run setup. Two reference implementations to pattern-match against:

- **[email-sweep](https://github.com/jasonjgarcia24/email-sweep)** — heavyweight setup (12 gates, OAuth, CLI on PATH, Gmail label sync, settings.json merge, account-match check)
- **[claude-dev-team](https://github.com/jasonjgarcia24/claude-dev-team)** — lightweight setup (symlink shims for agents/skills/commands so the personified agents can read their paired skills via stable paths)

Both follow the same shape. This skill describes that shape so you can apply it to a new plugin without re-deriving it.

## The lifecycle dance

Three flows. Each is a sequence of slash commands the user runs in Claude Code.

**Install** — 4 steps:

```
/plugin marketplace add <github-user>/<plugin-name>
/plugin install <plugin-name>@<marketplace-name>
/reload-plugins
/<plugin-name>:init
```

**Update** — 5 steps (uninstall first because `/plugin install` skips already-installed plugins):

```
/plugin marketplace update <marketplace-name>
/plugin uninstall <plugin-name>@<marketplace-name>
/plugin install <plugin-name>@<marketplace-name>
/reload-plugins
/<plugin-name>:init
```

**Uninstall** — 3 steps:

```
/<plugin-name>:init --remove
/plugin uninstall <plugin-name>@<marketplace-name>
/plugin marketplace remove <marketplace-name>
```

## Required pieces

Build these four things in the plugin repo:

1. **`.claude-plugin/plugin.json`** — plugin manifest (name, version, paths). See `references/plugin-json-templates.md`.
2. **`.claude-plugin/marketplace.json`** — marketplace metadata so `/plugin marketplace add` works. See `references/plugin-json-templates.md`.
3. **`commands/init.md`** — slash command with two modes: default (Setup) and `--remove` (Cleanup). See `references/init-template.md` for the full template.
4. **README install / upgrade / uninstall blocks** documenting all three flows above. See `references/readme-template.md` for the templates.

Standard plugin layout (`agents/`, `skills/`, `commands/`) auto-discovers — no need to declare these directories in `plugin.json`.

## The 8 design rules (non-negotiable)

These are the safety and consistency rules the two reference implementations enforce. Apply them to every plugin you author.

### 1. Init stays namespaced — no short form
Use `/<plugin-name>:init`, not `/init` or `/<plugin-name>-init`. Claude Code has a built-in `/init` (CLAUDE.md initialization) that the un-namespaced form would collide with. The namespaced form is unambiguous.

### 2. `--remove` only touches what Setup created
Never auto-delete user data: OAuth credentials, training logs, settings.json permission entries, external state (Gmail labels, GitHub stars, etc.). Print uninstall guidance for those instead, with the exact `rm` commands the user should run themselves.

### 3. Foreign-target symlink safety
Before removing a symlink, `readlink` it and verify the target contains your plugin's name. If the user has a symlink with the same name pointing elsewhere (e.g., from another bundle they installed), leave it alone. Pattern:

```bash
if [ -L "$dst" ]; then
  target=$(readlink "$dst")
  if echo "$target" | grep -q "<plugin-name>"; then
    rm "$dst"   # safe — it's ours
  else
    echo "kept: points elsewhere ($target)"
  fi
fi
```

### 4. Never auto-edit `~/.claude/settings.json`
It's the user's config. Print the `jq` merge command and ask them to run it. Modifying settings silently inside a slash command is a trust violation.

### 5. Never auto-invoke `/plugin uninstall`
Slash commands shouldn't trigger other slash commands. The `--remove` mode prints `/plugin uninstall` and `/plugin marketplace remove` for the user to run themselves.

### 6. Plugin-root discovery via `plugin.json` scan
Don't hardcode marketplace names. Scan `~/.claude/plugins/marketplaces/*/.claude-plugin/plugin.json` and match on the `name` field. Works regardless of which marketplace the user installed under.

### 7. Document the upgrade gotcha
`/plugin install` silently skips plugins that are already installed — the install completes "successfully" without pulling new content. The README's upgrade block must include the `/plugin uninstall` step before `/plugin install`, otherwise users will think they updated when they didn't.

### 8. Document `/reload-plugins`
After `/plugin install`, the new plugin commands are NOT callable in the current session until `/reload-plugins` runs. Don't omit it from the install dance — the missing reload is the second-most-common install failure (after the upgrade-skip from rule 7).

## Setup mode structure

For each piece of state the plugin needs (CLI symlink, permissions, OAuth, etc.), define a "Gate" with this shape:

| Field | Purpose |
|---|---|
| **Probe** | Detect current state. Idempotent — if already done, ✓ and continue. |
| **Fix** | The action to take if missing. Or print guidance for the user. |
| **Block?** | Does the rest of init depend on this? `yes` (abort) / `no` (continue) |
| **Output** | `[N/total] <Gate name> — <symbol> <one-line outcome>` where symbol is `✓ passed` / `→ fixing` / `⚠ needs you` / `✗ blocking` |

End with a Final report in one of three shapes (success / partial / aborted).

See `references/init-template.md` for the full template including output formatting, remediation blocks, and the canonical PLUGIN_ROOT discovery snippet.

## Cleanup mode structure

The `--remove` mode reverses Setup gates that created file-system shims. For each:

1. **Identify** the symlink/file Setup created
2. **Verify** it points at the plugin (foreign-target check from rule 3) before removing
3. **Skip** real files/directories — only remove symlinks
4. **Print** what's left untouched (sensitive state) and how the user can clean it up manually

End with a print-block listing the `/plugin uninstall` and `/plugin marketplace remove` commands the user should run next (rule 5).

See `references/init-template.md` for the full Cleanup mode template.

## Retrofitting an existing plugin

For a plugin that already exists (installable, working) but predates this pattern or has drifted from it, run this checklist against its README and `commands/init.md`. Any **NO** is a drift — fix it by copying the canonical shape from `references/readme-template.md` or `references/init-template.md`.

### README audit

| # | Check | Canonical source |
|---|---|---|
| 1 | Is the install-related section named `## Quick Start` (not `## Install`, `## Installation`, `## Setup`)? | `readme-template.md` — "Canonical order" |
| 2 | Is there a "Before you start" blockquote admonition at the top of `## Quick Start` for prereqs (connector auth, external accounts, Python version)? | `readme-template.md` — "Before you start" section |
| 3 | Is Uninstall its own `<details>` block placed **second**, right after Marketplace install (not buried as a sentence inside Marketplace install, not pushed to the end of the section)? | `readme-template.md` — "Uninstall block" |
| 4 | Does the Uninstall block enumerate exactly what `--remove` removes (symlinks) and what it does NOT touch (sensitive state)? | `readme-template.md` — "Uninstall block" |
| 5 | Does the Marketplace install block include the full Update dance (`/plugin marketplace update` → `/plugin uninstall` → `/plugin install` → `/reload-plugins` → `/<plugin>:init`) as its own code fence, not a one-line paragraph? | `readme-template.md` — "Marketplace install block" |
| 6 | Is `/reload-plugins` documented as a required step after `/plugin install`? (Rule 8.) | `SKILL.md` — "The 8 design rules" |
| 7 | Is the `/plugin install` skip-if-installed gotcha explicitly called out in the Update section? (Rule 7.) | `SKILL.md` — "The 8 design rules" |
| 8 | If the plugin has a short-form alias, is the "two ways to invoke" note placed as a blockquote **inside** the Marketplace `<details>` block, not as a separate top-level section? | `readme-template.md` — "Two-ways-to-invoke note" |
| 9 | Is the SSH-errors callout present in the Marketplace block? | `readme-template.md` — "Marketplace install block" |
| 10 | Are plugin-specific extras (OAuth, external-account linking, label sync) split into their own `<details>` blocks at the end of `## Quick Start`, not mixed into Marketplace install? | `readme-template.md` — "Plugin-specific extras blocks" |

### `commands/init.md` audit

| # | Check | Canonical source |
|---|---|---|
| 11 | Does the command have both Setup (default) and Cleanup (`--remove`) modes, dispatched from a single flag-parse step? | `init-template.md` — "Step 0 — Parse flag" |
| 12 | Does Cleanup mode `readlink` each symlink and verify the target contains the plugin name before removing it? (Rule 3 — foreign-target safety.) | `SKILL.md` — "The 8 design rules" |
| 13 | Does Cleanup mode refuse to delete real files/directories (only removes symlinks)? | `SKILL.md` — "Cleanup mode structure" |
| 14 | Does Cleanup mode **print** `/plugin uninstall` and `/plugin marketplace remove` for the user instead of auto-invoking them? (Rule 5.) | `SKILL.md` — "The 8 design rules" |
| 15 | Does any Gate that needs `~/.claude/settings.json` changes **print** the `jq` merge command instead of auto-editing? (Rule 4.) | `SKILL.md` — "The 8 design rules" |
| 16 | Is plugin-root discovery done by scanning `~/.claude/plugins/marketplaces/*/.claude-plugin/plugin.json` and matching on `name`, not by hardcoding the marketplace slug? (Rule 6.) | `init-template.md` — "PLUGIN_ROOT discovery" |
| 17 | Is the command namespaced as `/<plugin>:init` (not `/init` or `/<plugin>-init`)? (Rule 1.) | `SKILL.md` — "The 8 design rules" |

### Fix order

If multiple items fail, apply fixes in this order:

1. **Rename `## Install` → `## Quick Start`** (item 1) — everything else is organized under this heading.
2. **Extract Uninstall into its own block** (items 3, 4) — this is the most common drift and the highest reader impact.
3. **Break Update into its own code fence** (item 5) — often tangled up with item 3.
4. **Fill in missing safety items in `init.md`** (items 11–17) — these protect users; code-level fixes.
5. **Polish** (items 2, 6, 7, 8, 9, 10) — stylistic alignment.

After the fix pass, re-run the checklist — the plugin should be at 17/17.

## When NOT to use this pattern

- **Strictly read-only plugins that don't even want short-form invocation.** If you have no OAuth, no CLI on PATH, no settings.json merge, no skill-Read symlinks, AND you're happy with only the plugin-namespaced form (`<plugin>:<command>` / `<plugin>:<skill>`), you don't need a `:init` command — the install dance collapses to 3 steps. Note: even minimal read-only skill-only plugins often benefit from a one-gate init that creates a user-level skill symlink for short-form access. `claude-plugin-lifecycle` itself is an example of this — its init creates a single `~/.claude/skills/<plugin>/` symlink and that's it.
- **Plugins distributed only via local-clone** (`claude --plugin-dir`). The marketplace dance doesn't apply, but the README's manual-install section can still document the `ln -sf` pattern from rule 3.

## What goes where

```
your-plugin/
├── .claude-plugin/
│   ├── marketplace.json       # See references/plugin-json-templates.md
│   └── plugin.json
├── agents/                    # Auto-discovered (optional)
├── skills/                    # Auto-discovered (optional)
├── commands/
│   ├── init.md                # Setup + Cleanup modes (See references/init-template.md)
│   └── <other commands>.md
├── scripts/                   # Optional — CLI binaries that init can symlink to ~/.local/bin/
├── settings.fragment.json     # Optional — permission entries init's Gate prints for jq merge
├── README.md                  # See references/readme-template.md for install/upgrade/uninstall blocks
└── LICENSE
```

## References (load on demand)

- `references/plugin-json-templates.md` — `.claude-plugin/plugin.json` and `marketplace.json` shapes
- `references/init-template.md` — full `commands/init.md` template (Setup + Cleanup modes with all the safety patterns)
- `references/readme-template.md` — README install / upgrade / uninstall block templates
