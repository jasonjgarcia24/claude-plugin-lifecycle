# `commands/init.md` template

Full template for the init command. Replace `<plugin-name>`, `<marketplace-name>`, `<plugin-display-name>`, and the gate-specific content.

The template combines two modes (Setup + Cleanup) in one file with flag-based dispatch.

## Frontmatter

```yaml
---
description: Setup or cleanup for <plugin-display-name>. Default runs first-run setup — <list the gates: e.g., "verifies CLI on PATH, Python deps, Claude Code permissions, OAuth credentials + token, syncs the X taxonomy, cross-checks Y"> (N gates). Use `--remove` to clean up the user-level shims setup created. Idempotent — safe to re-run either mode.
---
```

## Header + dispatch

```markdown
# <plugin-name>:init [--remove]

Two modes, dispatched by flag.

| Flag | Mode | What it does |
|------|------|--------------|
| (none) | **Setup** | Run the N-gate first-run setup. |
| `--remove` | **Cleanup** | Remove the user-level shims setup created. Print uninstall guidance for the rest. |

Both modes are idempotent — safe to re-run.

## Step 0 — Parse flag and dispatch

Inspect `$ARGUMENTS` (or the user's invocation text):

| Flag | Section to follow |
|------|-------------------|
| (none) | **Setup mode** below — skip the Cleanup mode section. |
| `--remove` | **Cleanup mode** below — skip the Setup mode section. |

If both flags appear, prefer `--remove` (cleanup wins).

---
```

## Setup mode skeleton

```markdown
# Setup mode (default)

First-run setup. **Does not <do the plugin's main work>.** Idempotent — re-running only fixes what's missing.

At the end of a successful run, the user has:
- <piece 1>
- <piece 2>
- ...

## Output format

Every setup run produces three kinds of output: an opening banner once, a status line per gate as each one finishes, and a final report.

### Opening banner

```
/<plugin-name>:init — first-run setup
Checking N gates. <Optional caveat about user interaction needed at any gate.>
Legend: ✓ passed · → fixing · ⚠ needs you · ✗ blocking
```

### Per-gate status line

```
[K/N] <Gate name> — <symbol> <one-line outcome>
```

If a gate does real work, print a `→ fixing` line when starting and a final `✓` / `⚠` / `✗` line when done.

### Remediation block (when a gate is ⚠ or ✗)

Standard form: **What's wrong** (one sentence), **Next step** (numbered actions), **Blocking** (yes/no).

```
[K/N] <Gate name> — ⚠ needs you
  What's wrong:  <one sentence in plain English>
  Next step:
    1. <concrete action, ideally a runnable command>
    2. <next step>
  Blocking: yes — <which subsequent gates are paused>
```

For `✗` (hard fail), append: `Aborting init. Re-run /<plugin-name>:init after fixing.`

### Final report

Three shapes — success / partial / aborted. See email-sweep's commands/init.md for filled-out examples.

## Finding plugin-root

Run once at the start to discover where the plugin is installed (works regardless of marketplace name):

```bash
PLUGIN_ROOT=""
for d in ~/.claude/plugins/marketplaces/*/; do
  manifest="$d/.claude-plugin/plugin.json"
  if [ -f "$manifest" ]; then
    name=$(python3 -c "import json,sys; print(json.load(open(sys.argv[1])).get('name',''))" "$manifest" 2>/dev/null || \
           grep -E '"name"\s*:\s*"' "$manifest" | head -1 | sed -E 's/.*"name"\s*:\s*"([^"]+)".*/\1/')
    if [ "$name" = "<plugin-name>" ]; then
      PLUGIN_ROOT="${d%/}"
      break
    fi
  fi
done

# Optional: fallback to dev-clone locations if marketplace install isn't the source of truth
[ -z "$PLUGIN_ROOT" ] && PLUGIN_ROOT="$(ls -d ~/code/<plugin-name> ~/Documents/<plugin-name> 2>/dev/null | head -1)"

if [ -z "$PLUGIN_ROOT" ] || [ ! -f "$PLUGIN_ROOT/<expected-marker-file>" ]; then
  echo "Plugin install broken — abort with clear error." >&2
  exit 1
fi
```

## Gate template

For each gate (one per piece of setup state):

```markdown
## Gate K — <descriptive name>

[State the goal in one sentence: "Ensure <X> exists at <path> with <property>."]

- **Probe**: <command to detect current state>
- **Fix**: <command(s) to make it true, or "print walkthrough and wait for user">
- **Verify**: <command to confirm fix worked>
- **Blocking?**: yes / no
- **Safety rule**: <if applicable — e.g., "Never edit ~/.claude/settings.json silently">
```

Concrete examples (see email-sweep's gates 1-12):
- Verify a Python dep is importable
- Symlink a CLI binary into `~/.local/bin/`
- Symlink a slash command alias into `~/.claude/commands/`
- Merge permission entries into `~/.claude/settings.json` (print jq command, never auto-run)
- Walk the user through OAuth setup if credentials are missing
- Sync external state (e.g., labels) via the plugin's CLI

## Setup mode safety rules

- **Never** auto-mutate `~/.claude/settings.json` — print `jq` merge and wait.
- **Never** run package-manager installs (`pip install`, `npm install`) yourself — print and wait.
- **Never** download or commit OAuth credentials to the repo.
- **Never** proceed past identity-verification gates (account-match, key-fingerprint) on a mismatch.
- Each gate is independent — one failing gracefully shouldn't kill subsequent gates unless it's a true dependency.
```

## Cleanup mode skeleton

```markdown
---

# Cleanup mode (`--remove`)

Removes the user-level shims that Setup mode created. **Does not <do the plugin's main work>. Never auto-touches sensitive state** — <list the sensitive things this plugin handles: OAuth credentials, training data, etc.>

At the end of a successful run, the user has:

- <symlink-1> removed (only if it points at <plugin-name>)
- <symlink-2> removed (only if it points at <plugin-name>)
- A printed checklist for what to do about <sensitive state list> — left alone by default

This command does NOT actually invoke `/plugin uninstall` itself. Cleanup mode only handles the file-system shim removal; full plugin teardown requires the two slash commands at the end.

## Cleanup implementation

```bash
removed=0
foreign=0
not_symlink=0
absent=0

remove_symlink() {
  local dst="$1"
  local label="$2"
  if [ -L "$dst" ]; then
    local target=$(readlink "$dst")
    if echo "$target" | grep -q "<plugin-name>"; then
      rm "$dst"
      echo "  ✓ removed: $label"
      removed=$((removed+1))
    else
      echo "  ⚠ kept: $label — symlink points elsewhere ($target); not touching"
      foreign=$((foreign+1))
    fi
  elif [ -e "$dst" ]; then
    echo "  ⚠ kept: $label — exists but is not a symlink (real file); not touching"
    not_symlink=$((not_symlink+1))
  else
    absent=$((absent+1))
  fi
}

# Call remove_symlink for each shim Setup created. Examples:
remove_symlink "$HOME/.local/bin/<your-cli>" "~/.local/bin/<your-cli>"
remove_symlink "$HOME/.claude/commands/<your-short-form>.md" "~/.claude/commands/<your-short-form>.md"
# Add one per shim Setup creates.

echo ""
echo "<plugin-name>:init --remove complete — $removed removed, $absent already absent, $foreign kept (foreign), $not_symlink kept (not a symlink)."
echo ""
echo "Items NOT touched (manage them yourself if you want full cleanup):"
echo ""
echo "  <path-1>   ← <description, e.g., 'OAuth client (sensitive)'>"
echo "  <path-2>   ← <description, e.g., 'Training log (deleting loses your X history)'>"
echo "  ~/.claude/settings.json   ← Has <plugin-name> permission entries from setup Gate K"
echo ""
echo "If you want full cleanup, manually:"
echo "  rm -rf <paths>"
echo "  Edit ~/.claude/settings.json to remove the <plugin-name> permissions block (back up first)"
echo ""
echo "To uninstall the plugin itself:"
echo ""
echo "  /plugin uninstall <plugin-name>@<marketplace-name>"
echo "  /plugin marketplace remove <marketplace-name>"
echo ""
echo "(Skipping those keeps the plugin installed — symlinks can be recreated with /<plugin-name>:init.)"
```

## Cleanup safety rules

- **Never** auto-edit `~/.claude/settings.json` — print remediation instead.
- **Never** auto-delete OAuth credentials or tokens — print warnings + manual `rm` commands.
- **Never** auto-delete user data (training logs, decisions logs, history files).
- **Never** auto-delete external state (labels in Gmail, stars on GitHub, channels in Slack, etc.) — those live in the user's external account.
- Only remove symlinks that point at `<plugin-name>` paths — leave foreign symlinks alone (foreign-target safety).
- **Never** auto-invoke `/plugin uninstall` — print the command and let the user decide.
```

## Reference implementations

- [`claude-dev-team/commands/init.md`](https://github.com/jasonjgarcia24/claude-dev-team/blob/main/commands/init.md) — minimal: 13 symlinks (5 agents + 6 skills + 2 commands), no OAuth or external state
- [`email-sweep/commands/init.md`](https://github.com/jasonjgarcia24/email-sweep/blob/main/commands/init.md) — full 12 gates: Python deps, CLI symlink, command alias, settings perms, OAuth credentials, OAuth token, account match, taxonomy review, label sync, log dir, rules review, dry-run verification
