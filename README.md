# test-skill-marketplace

A plugin marketplace for testing how VS Code agent handles skill plugin updates.

## Structure

```
.claude-plugin/
  marketplace.json                  ← marketplace catalog (Claude/VS Code format)
plugins/
  update-test-plugin/
    .claude-plugin/
      plugin.json                   ← plugin manifest (version lives here)
    skills/
      greet/SKILL.md                ← skill v1 — greets with version tag
      plugin-status/SKILL.md        ← skill v1 — reports installed version
.github/copilot/settings.json       ← auto-registers marketplace in VS Code Copilot
.claude/settings.json               ← auto-registers marketplace in Claude Code
```

## How to test updates

### 1. Add the marketplace (first time only)

**VS Code Copilot** — add to your user/workspace `settings.json`:
```json
"chat.plugins.marketplaces": ["dnns92/test-skill-marketplace"]
```
Then open the Extensions view, search `@agentPlugins`, and install `update-test-plugin`.

**Claude Code** — run inside a session:
```
/plugin marketplace add dnns92/test-skill-marketplace
/plugin install update-test-plugin@test-skill-marketplace
```

Or, if you clone this repo and open it in VS Code, the `.github/copilot/settings.json` / `.claude/settings.json` files automatically register the marketplace.

### 2. Verify the installed version

Use the `plugin-status` skill in chat:
```
/update-test-plugin:plugin-status
```

### 3. Publish an update

1. Edit skill content in `plugins/update-test-plugin/skills/`
2. Bump `"version"` in `plugins/update-test-plugin/.claude-plugin/plugin.json` (e.g. `1.0.0` → `1.1.0`)
3. Bump `"version"` in `.claude-plugin/marketplace.json` for the same plugin entry
4. Push to `main`

### 4. Pull the update

**VS Code**: run `Extensions: Check for Extension Updates` from the Command Palette.

**Claude Code**:
```
/plugin marketplace update test-skill-marketplace
/plugin update update-test-plugin@test-skill-marketplace
```

### 5. Confirm the update applied

Run `plugin-status` again — the version tag in the response should match your new version.

## Version resolution

VS Code / Claude Code resolves the plugin version from the first source that provides it:

1. `version` in `plugin.json` ← **used here**
2. `version` in `marketplace.json` plugin entry ← kept in sync as a backup
3. git commit SHA (used when both are omitted)

> **Tip:** To make every `git push` count as a new version (no manual bumping needed), remove the `version` field from both `plugin.json` and the marketplace entry.
