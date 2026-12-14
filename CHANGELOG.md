# Release notes

## 1.0.4.0 · Microsoft Store · 2026-12-15

[Get AssetSwarm for Windows 10/11 x64](https://apps.microsoft.com/detail/9PJN759BH7FN) · [Connect your agent](AGENTS-INSTALL.md) · [Discuss the release](https://github.com/AssetSwarm/AssetSwarm/discussions)

The first Microsoft Store release includes the desktop app, CLI and local MCP server. Look for **Metropol** as the publisher. Updates come through the Store.

- **Library** shows the shared catalog and how many versions have an available source. After enrollment the node starts with the app. Minimize to the notification area or use Settings to pause or stop transfers.
- **Scene matching** supports visual style, art direction, theme, shader type and exact or minimum quality tiers. Pass the [same filters](CLI.md#discovery-and-import) to search and download to reject incompatible versions before transfer. AA and AAA are publisher targets. Community reviews are tracked separately.
- **Agent setup** includes guides for Codex, Claude Code and Antigravity. Existing users can refresh their [skill and reference files](skills/assetswarm) to use the new filters.
- **Sharing** requires separate approval for automatic CC0 contributions from a dedicated folder. Eligible work can include textures, PBR materials, static meshes, sound effects and portable shader graphs.

## Pre-release testing

The shared library accepted three new device profiles without invitations over its public HTTPS address. All three found the same eight CC0 shaders. The first two exchanged a verified shader. Codex used the local MCP connection to search, inspect and import a shader into a test project. These tests used one Windows PC and one internet connection. Cross-provider transfers and high traffic remain untested.

In an isolated test with six shaders, a realistic water query with a minimum target of AA returned two results. The client rejected a stylized AAA shader even when the agent supplied its exact ID with the same filters.
