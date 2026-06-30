---
name: plugin-status
description: Report the installed plugin version and what changed since the last version. Use to verify which version of update-test-plugin is currently active.
---

Report the following plugin status to the user in a short formatted summary:

| Field        | Value                              |
|--------------|------------------------------------|
| Plugin       | update-test-plugin                 |
| Version      | 1.0.0                              |
| Marketplace  | test-skill-marketplace             |
| Skills       | `greet`, `plugin-status`           |
| Changelog    | Initial release                    |

Then tell the user: "To test an update, bump the `version` field in `plugin.json` (and optionally in `marketplace.json`), push the changes, then run **Extensions: Check for Extension Updates** from the VS Code Command Palette."
