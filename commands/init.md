---
description: Setup or cleanup for claude-plugin-lifecycle. Default creates a user-level skill symlink at `~/.claude/skills/claude-plugin-lifecycle/` so the skill is addressable by its short name (not just the plugin-namespaced form `claude-plugin-lifecycle:claude-plugin-lifecycle`). Use `--remove` to undo. Idempotent — safe to re-run either mode.
---

# claude-plugin-lifecycle:init [--remove]

Two modes, dispatched by flag.

| Flag | Mode | What it does |
|------|------|--------------|
| (none) | **Setup** | Create 1 user-level skill symlink at `~/.claude/skills/claude-plugin-lifecycle/`. |
| `--remove` | **Cleanup** | Remove the skill symlink. Print uninstall guidance for the plugin itself. |

Both modes are idempotent — safe to re-run.

## Step 0 — Parse flag and dispatch

Inspect `$ARGUMENTS` (or the user's invocation text):

| Flag | Section to follow |
|------|-------------------|
| (none) | **Setup mode** below — skip the Cleanup mode section. |
| `--remove` | **Cleanup mode** below — skip the Setup mode section. |

If both flags appear, prefer `--remove` (cleanup wins).

---

# Setup mode (default)

Create the user-level skill symlink that makes this skill addressable by its short name in addition to the plugin-namespaced form.

## Why this exists

The plugin install puts the skill at `~/.claude/plugins/marketplaces/<marketplace>/skills/claude-plugin-lifecycle/`. Claude Code exposes it as `claude-plugin-lifecycle:claude-plugin-lifecycle` (double namespace because the plugin name matches the skill name). That's verbose.

Creating a user-level symlink at `~/.claude/skills/claude-plugin-lifecycle/` gives you the short form `claude-plugin-lifecycle` in addition to the namespaced form — same content, two names. Matches the pattern `claude-dev-team`'s init uses for its 6 skills.

If you're fine with the namespaced-only form and don't want the symlink, skip running `:init` entirely — the plugin works without it.

## When to run

- **Once after installing the plugin** (`/plugin install claude-plugin-lifecycle@jason-claude-plugin-lifecycle`)
- **After updating the plugin** — re-run to point the symlink at the newly-installed version
- **Any time the symlink is missing or stale**

## What it creates

One symlink:

| Symlink at | Points to |
|---|---|
| `~/.claude/skills/claude-plugin-lifecycle` | `<plugin-root>/skills/claude-plugin-lifecycle` |

`<plugin-root>` is discovered dynamically by scanning `~/.claude/plugins/marketplaces/*/.claude-plugin/plugin.json` for the entry whose `name` is `claude-plugin-lifecycle`. Works regardless of which marketplace the user installed under.

## Setup implementation

Run the following Bash sequence:

```bash
set -e

# Discover plugin install root
PLUGIN_ROOT=""
for d in ~/.claude/plugins/marketplaces/*/; do
  manifest="$d/.claude-plugin/plugin.json"
  if [ -f "$manifest" ]; then
    name=$(python3 -c "import json,sys; print(json.load(open(sys.argv[1])).get('name',''))" "$manifest" 2>/dev/null || \
           grep -E '"name"\s*:\s*"' "$manifest" | head -1 | sed -E 's/.*"name"\s*:\s*"([^"]+)".*/\1/')
    if [ "$name" = "claude-plugin-lifecycle" ]; then
      PLUGIN_ROOT="${d%/}"
      break
    fi
  fi
done

if [ -z "$PLUGIN_ROOT" ]; then
  echo "✗ claude-plugin-lifecycle plugin not found in ~/.claude/plugins/marketplaces/." >&2
  echo "  Run: /plugin marketplace add jasonjgarcia24/claude-plugin-lifecycle" >&2
  echo "       /plugin install claude-plugin-lifecycle@jason-claude-plugin-lifecycle" >&2
  echo "       /reload-plugins" >&2
  echo "  Then re-run /claude-plugin-lifecycle:init." >&2
  exit 1
fi

echo "Plugin root: $PLUGIN_ROOT"
echo ""
mkdir -p ~/.claude/skills

src="$PLUGIN_ROOT/skills/claude-plugin-lifecycle"
dst="$HOME/.claude/skills/claude-plugin-lifecycle"

if [ ! -d "$src" ]; then
  echo "✗ source missing at $src — plugin install is incomplete." >&2
  exit 1
fi

ln -sfn "$src" "$dst"
echo "  ✓ claude-plugin-lifecycle → $dst"
echo ""
echo "claude-plugin-lifecycle:init complete — 1 symlink created."
echo ""
echo "The skill is now addressable as:"
echo "  claude-plugin-lifecycle                        (short form — via user-level symlink)"
echo "  claude-plugin-lifecycle:claude-plugin-lifecycle  (plugin-namespaced form)"
```

Report the command output verbatim. If `source missing`, surface that — it means the plugin install didn't land the skill content; `/plugin install` needs to be re-run fresh.

---

# Cleanup mode (`--remove`)

Remove the user-level skill symlink that Setup mode creates, and print guidance for fully uninstalling the plugin.

## What it does

1. Removes the symlink at `~/.claude/skills/claude-plugin-lifecycle` — but **only if** it points at a `claude-plugin-lifecycle` location. A symlink with the same name pointing elsewhere (user-managed, from another bundle) is left alone.
2. Prints `/plugin uninstall` and `/plugin marketplace remove` commands for the user to run if they want to fully remove the plugin.

This command does NOT actually invoke `/plugin uninstall` itself — that's a Claude Code slash command, not a Bash command. Cleanup mode only handles the file-system shim removal; full plugin teardown requires the two slash commands at the end.

## Cleanup implementation

Run the following Bash sequence:

```bash
removed=0
foreign=0
not_symlink=0
absent=0

dst="$HOME/.claude/skills/claude-plugin-lifecycle"
label="~/.claude/skills/claude-plugin-lifecycle"

if [ -L "$dst" ]; then
  target=$(readlink "$dst")
  if echo "$target" | grep -q "claude-plugin-lifecycle"; then
    rm "$dst"
    echo "  ✓ removed: $label"
    removed=$((removed+1))
  else
    echo "  ⚠ kept: $label — symlink points elsewhere ($target); not touching"
    foreign=$((foreign+1))
  fi
elif [ -e "$dst" ]; then
  echo "  ⚠ kept: $label — exists but is not a symlink (real dir); not touching"
  not_symlink=$((not_symlink+1))
else
  absent=$((absent+1))
fi

echo ""
echo "claude-plugin-lifecycle:init --remove complete — $removed removed, $absent already absent, $foreign kept (foreign), $not_symlink kept (not a symlink)."
echo ""
echo "The short-form skill name is no longer available, but the namespaced form"
echo "(claude-plugin-lifecycle:claude-plugin-lifecycle) still works until /plugin uninstall."
echo ""
echo "To uninstall the plugin itself:"
echo ""
echo "  /plugin uninstall claude-plugin-lifecycle@jason-claude-plugin-lifecycle"
echo "  /plugin marketplace remove jason-claude-plugin-lifecycle"
echo ""
echo "(Skipping those keeps the plugin installed — the symlink can be recreated with /claude-plugin-lifecycle:init.)"
```

Report the command output verbatim.

## Cleanup safety rules

- Never remove a symlink that points outside `claude-plugin-lifecycle` paths — the user might be using the same name from another bundle.
- Never remove a real directory at `~/.claude/skills/claude-plugin-lifecycle/` — that's user content, not something this command created.
- Never modify `~/.claude/settings.json` or any other Claude Code config — this plugin never touches it to begin with.
- Never auto-invoke `/plugin uninstall` — print the command and let the user decide.
