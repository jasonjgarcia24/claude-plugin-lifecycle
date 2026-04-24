# Claude Plugin Lifecycle

**A Claude Code skill that documents the canonical plugin install / init / uninstall lifecycle.**

When you build a Claude Code plugin that needs first-run setup — CLI symlinks, OAuth flows, settings.json permission merges, label/data sync, user-level shim symlinks — you want its install / upgrade / uninstall to feel consistent with other plugins. This skill codifies the pattern lived in by two reference implementations so you don't have to re-derive it.

- **[email-sweep](https://github.com/jasonjgarcia24/email-sweep)** — heavyweight setup (12 gates, OAuth, CLI on PATH, Gmail label sync, settings.json merge, account-match check)
- **[claude-dev-team](https://github.com/jasonjgarcia24/claude-dev-team)** — lightweight setup (symlink shims for agents/skills/commands so personified agents can read their paired skills via stable paths)

Both follow the same shape. This skill describes that shape.

---

## What's inside

The `claude-plugin-lifecycle` skill covers:

- **The 3 lifecycle flows** — install (4 steps), update (5 steps because `/plugin install` skips already-installed), uninstall (3 steps)
- **Required pieces** — `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `commands/init.md` with Setup/Cleanup modes, README install/upgrade/uninstall blocks
- **The 8 design rules** — init stays namespaced, `--remove` only touches what Setup created, foreign-target symlink safety, never auto-edit `settings.json`, never auto-invoke `/plugin uninstall`, plugin-root discovery via `plugin.json` scan, document the upgrade gotcha, document `/reload-plugins`
- **Setup mode structure** — gate shape (probe / fix / block? / output), output format, final report shapes
- **Cleanup mode structure** — foreign-target check + sensitive-state carve-outs

Three reference files load on demand:

- `plugin-json-templates.md` — exact JSON shapes for `.claude-plugin/plugin.json` and `marketplace.json`
- `init-template.md` — full `commands/init.md` template (Setup + Cleanup with the foreign-target-safe `remove_symlink` bash function and canonical plugin-root discovery)
- `readme-template.md` — README install / upgrade / uninstall block templates

---

## Quick Start

<details>
<summary><b>Claude Code — Marketplace (recommended)</b></summary>

```
/plugin marketplace add jasonjgarcia24/claude-plugin-lifecycle
/plugin install claude-plugin-lifecycle@jason-claude-plugin-lifecycle
/reload-plugins
/claude-plugin-lifecycle:init
```

The first two add the marketplace and install the plugin; the third reloads the current session so the new commands are callable without restarting Claude Code; the fourth creates a user-level symlink at `~/.claude/skills/claude-plugin-lifecycle/` pointing into the plugin install, giving you short-form access to the skill (`claude-plugin-lifecycle`) in addition to the plugin-namespaced form (`claude-plugin-lifecycle:claude-plugin-lifecycle`). `/claude-plugin-lifecycle:init` is idempotent — re-running it only fixes what's missing.

To pull a newer version later:

```
/plugin marketplace update jason-claude-plugin-lifecycle
/plugin uninstall claude-plugin-lifecycle@jason-claude-plugin-lifecycle
/plugin install claude-plugin-lifecycle@jason-claude-plugin-lifecycle
/reload-plugins
/claude-plugin-lifecycle:init
```

(The explicit `/plugin uninstall` in the middle is deliberate — `/plugin install` silently skips already-installed plugins, so a vanilla rerun won't pick up upstream changes. This gotcha is one of the 8 design rules the skill itself documents.)

> **SSH errors?** The marketplace clones repos via SSH. If you don't have SSH keys set up on GitHub, either [add your SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) or switch to HTTPS for fetches only:
> ```bash
> git config --global url."https://github.com/".insteadOf "git@github.com:"
> ```

</details>

<details>
<summary><b>Uninstall</b></summary>

Three steps. The first cleans up the user-level symlink init created; the next two remove the plugin and marketplace.

```
/claude-plugin-lifecycle:init --remove
/plugin uninstall claude-plugin-lifecycle@jason-claude-plugin-lifecycle
/plugin marketplace remove jason-claude-plugin-lifecycle
```

**`--remove` removes** (only if it exists and points at a claude-plugin-lifecycle path):

- `~/.claude/skills/claude-plugin-lifecycle` symlink (the short-form alias for the skill)

**`--remove` does NOT touch:**

- The plugin install itself at `~/.claude/plugins/...` — that goes away when you run `/plugin uninstall`
- `~/.claude/settings.json` — this plugin never writes to it
- Any user-created skills, agents, or commands that happen to share the name

</details>

---

## When to use this skill

Invoke it whenever you're authoring a new Claude Code plugin (or refactoring an existing one) that needs more than a trivial `/plugin install` to be functional. You'll get:

- The canonical directory layout
- Filled-in templates for `plugin.json`, `marketplace.json`, `commands/init.md`, and the README blocks
- Explicit design rules that prevent the common foot-guns (silent settings.json edits, foreign-symlink clobbers, auto-deletion of user data, missing `/reload-plugins` steps, the `/plugin install` upgrade-skip trap)

Pattern-matching against two real implementations (email-sweep + claude-dev-team) is much faster than deriving the lifecycle from first principles.

---

## When NOT to use this pattern

- **Pure read-only plugins** (no OAuth, no CLI on PATH, no settings.json merge, no skill-Read symlinks). They don't need a `:init` command; install collapses to 3 steps. This plugin itself is an example — it only ships a skill, so it has no `:init`.
- **Plugins distributed only via local-clone** (`claude --plugin-dir`). The marketplace dance doesn't apply, but the README's manual-install section can still document the `ln -sf` pattern.

---

## Project structure

```
claude-plugin-lifecycle/
├── .claude-plugin/
│   ├── marketplace.json      # enables /plugin marketplace add
│   └── plugin.json           # plugin manifest
├── skills/
│   └── claude-plugin-lifecycle/
│       ├── SKILL.md          # lean entry point
│       └── references/       # load-on-demand templates
│           ├── plugin-json-templates.md
│           ├── init-template.md
│           └── readme-template.md
├── README.md
└── LICENSE
```

---

## Origin

Developed in [jasonjgarcia24/my-claude-tools](https://github.com/jasonjgarcia24) as a companion to the [email-sweep](https://github.com/jasonjgarcia24/email-sweep) and [claude-dev-team](https://github.com/jasonjgarcia24/claude-dev-team) plugins, which served as the two reference implementations the skill is derived from. Extracted here as a self-contained skill plugin for easier sharing.

---

## License

MIT — see [LICENSE](LICENSE).
