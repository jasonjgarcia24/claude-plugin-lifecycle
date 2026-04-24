# Plugin manifest templates

Two JSON files at the plugin repo root, both inside `.claude-plugin/`.

## `.claude-plugin/plugin.json`

The plugin manifest. Read by Claude Code on `/plugin install`.

```json
{
  "name": "<plugin-name>",
  "description": "<one-paragraph description used in /plugin list and the marketplace UI>",
  "version": "0.1.0",
  "author": {
    "name": "<your name>"
  },
  "homepage": "https://github.com/<github-user>/<plugin-name>",
  "repository": "https://github.com/<github-user>/<plugin-name>",
  "license": "MIT",
  "commands": "./commands",
  "skills": "./skills"
}
```

**Field notes:**

- **`name`**: lowercase-kebab-case. This is what `<plugin-name>` resolves to in the install commands. Slash commands get prefixed as `/<plugin-name>:<command-name>`.
- **`commands`** and **`skills`**: relative paths to the directories Claude Code should load. Both are optional — if a directory exists at the standard path (`./commands`, `./skills`, `./agents`) and the field is absent, auto-discovery still works.
- **`agents`**: do NOT add this field. Agents are auto-discovered from `./agents/` when present. The `agents` field is not in the schema and will fail validation.
- **`mcpServers`**: add only if the plugin ships an MCP server. See chrome-devtools-mcp's plugin.json for the shape.
- **`license`**: must match (or be compatible with) any upstream you forked from. MIT works for most cases.

## `.claude-plugin/marketplace.json`

Enables `/plugin marketplace add <github-user>/<plugin-name>`. Without this file, only direct-install paths (`claude --plugin-dir`, manual symlinks) work.

```json
{
  "name": "<marketplace-name>",
  "owner": {
    "name": "<your name>"
  },
  "metadata": {
    "description": "<one-line description shown in marketplace listings>"
  },
  "plugins": [
    {
      "name": "<plugin-name>",
      "source": {
        "source": "github",
        "repo": "<github-user>/<plugin-name>"
      },
      "description": "<one-paragraph description for this specific plugin>"
    }
  ]
}
```

**Field notes:**

- **`name` (outer, `marketplace-name`)**: the marketplace identifier used in `/plugin install <plugin-name>@<marketplace-name>`. By convention, prefix with your GitHub handle to avoid collisions: e.g., `jason-email-sweep`, `jason-claude-dev-team`. This name is independent of the plugin name.
- **`plugins[].name`**: must match the `name` field in `plugin.json`.
- **`plugins[].source.repo`**: the `<github-user>/<repo-name>` slug. Don't include `https://github.com/` or `.git`.

A single marketplace can contain multiple plugins — the `plugins` array supports that. For one-plugin-per-marketplace (the common case), just include one entry.

## Real examples

- [`claude-dev-team`'s plugin.json](https://github.com/jasonjgarcia24/claude-dev-team/blob/main/.claude-plugin/plugin.json) — minimal: name, description, version, author, repository, license, commands, skills
- [`email-sweep`'s plugin.json](https://github.com/jasonjgarcia24/email-sweep/blob/main/.claude-plugin/plugin.json) — same shape
- [`agent-skills`'s plugin.json](https://github.com/addyosmani/agent-skills/blob/main/.claude-plugin/plugin.json) — even more minimal (just commands, no skills field — relies on auto-discovery)
