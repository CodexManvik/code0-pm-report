# Marketplace listing check (evidence for opportunity #1)

Checked 11 Dec 2026 through the public VS Code Marketplace gallery API (`POST https://marketplace.visualstudio.com/_apis/public/gallery/extensionquery`, filter `frigga.code0`).

| Field | Value returned |
|---|---|
| Display name | CodeZero AI IDE |
| Latest version | 2.3.0 |
| Categories | `SCM Providers`, `Visualization` |
| Files in the 2.3.0 package | Manifest, Details (README), License, icons, VSIX manifest, package, signature. **No changelog asset**, so the listing has no changelog to show |

Provider list: the README says Claude Code only. The extension's AI Provider picker offers Claude, Codex, Copilot, Cursor and OpenRouter ([provider_picker.jpg](provider_picker.jpg)).
