# Meta Spatial SDK — Templates

This repository contains starter templates for the **Meta Spatial SDK**, which builds spatial/MR apps for **Meta Quest VR/MR headsets** (not standard Android phone/tablet apps).

Each template subdirectory is a standalone Gradle project with its own `AGENTS.md` describing the SDK architecture.

## Docs

https://developers.meta.com/vr/llmstxt/documentation/spatial-sdk/llms.txt/

## Meta VR AI tooling

Use `npx -y metavr@latest init` to configure your AI agent. Use Meta VR CLI (`metavr`) for connected-device work and live Horizon OS documentation.

Native CLI installation (macOS / Linux):

```sh
curl -fsSL https://developers.meta.com/vr/install-cli/ | sh
```

Native CLI installation (Windows PowerShell):

```powershell
iwr -useb https://developers.meta.com/vr/install-cli/windows/ | iex
```

After a native install, run `metavr init` to configure your AI agent.

The native CLI runs without Node.js. The checked-in project MCP configurations `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, `opencode.jsonc` still launch `npx -y metavr@latest`, so those entries require Node.js. `metavr init` sets up global agent configuration; it does not rewrite these project files.

For a local native override, keep the existing `metavr` entry and other client-specific fields (such as `type`, `enabled`, and `env`, if present). In `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, set `command` to `"metavr"` and `args` to `["mcp", "server"]`. In `opencode.jsonc`, set the entry's `command` array to `["metavr", "mcp", "server"]`. Use the executable on `PATH`, not an absolute host path. Keep the override local; the repository defaults remain `npx -y metavr@latest`.
