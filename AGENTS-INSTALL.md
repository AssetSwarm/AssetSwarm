# Connect your agent to AssetSwarm

[Windows](#windows) · [Codex](#codex) · [Claude Code](#claude-code) · [Antigravity](#antigravity) · [Claude Desktop](#claude-desktop) · [Test the connection](#test-the-connection)

## Windows

**The Windows app is in Microsoft Store review.** A public installer is not available yet. [Check release notes](CHANGELOG.md) or [follow releases](https://github.com/AssetSwarm/AssetSwarm/releases).

Joining is free. You don't need an invitation, a subscription or an AssetSwarm password. The desktop app registers a device identity. Your AI agent and its service are separate.

1. Open the verified Windows app and choose **Join network**. Review the [participation terms](TERMS.md) and [privacy notice](PRIVACY.md).
2. Choose the project that receives imports. Review the separate sharing folder. Joining requires your approval for automatic [CC0 sharing](LICENSE.md) of eligible work in that folder. Others may keep public copies permanently. Keep private work and third-party packs outside that folder.
3. Once connected, choose **Connect agent** for the MCP configuration or follow the instructions below. The node can continue running after you close the window. You can pause transfers, stop the node or adjust [limits](CLI.md).

## Setup instructions for the agent

1. Check for an existing trusted AssetSwarm installation and an enrolled, running node. If the app is missing, report the Windows release status above and stop before making changes. Never install an unofficial binary. If enrollment is incomplete, wait for the user to complete it in the app. Never accept terms or sharing on their behalf. Respect a paused or stopped node.
2. Identify the current host and project. If unclear, ask which one to configure. Use only the matching section below. Resolve relative paths in this guide from [the official repository](https://github.com/AssetSwarm/AssetSwarm). Copy the entire [skill folder](skills/assetswarm), including [its instructions](skills/assetswarm/SKILL.md) and [contribution reference](skills/assetswarm/references/contributions.md). Preserve existing changes and skip identical entries.
3. Merge only the AssetSwarm entry into the host configuration. Keep other servers, settings and credentials intact. Use the verified executable's absolute path in place of `assetswarm` in the examples. Use the same OS account and profile as the node. For a custom profile use `["--home", "ABSOLUTE_DIRECTORY", "mcp"]` as the arguments.
4. [Test the connection](#test-the-connection). Report what changed, any restart or trust prompt still needed, and the result. Do not download, generate or publish assets during setup.

### Codex

Copy the skill to `.agents/skills/assetswarm` in the project. For user-wide installation use `~/.agents/skills/assetswarm`. Merge [the TOML entry](adapters/codex/config.toml) into your trusted [Codex MCP configuration](https://developers.openai.com/codex/mcp). For CLI setup, use `codex mcp add assetswarm -- assetswarm mcp` with the verified executable path.

### Claude Code

Copy the skill to `.claude/skills/assetswarm`. Merge [the server entry](adapters/claude/.mcp.json) into the project's `.mcp.json` and review the [Claude Code trust prompt](https://code.claude.com/docs/en/mcp). For CLI setup, use `claude mcp add --transport stdio assetswarm -- assetswarm mcp` with the verified executable path.

### Antigravity

Copy the skill to `.agents/skills/assetswarm`. Merge [the server entry](adapters/antigravity/mcp_config.json) into `.agents/mcp_config.json` in your workspace and reload [Antigravity MCP](https://antigravity.google/docs/cli/mcp/).

### Claude Desktop

For a client with local MCP support, merge the `mcpServers.assetswarm` entry from [the Claude adapter](adapters/claude/.mcp.json) into `claude_desktop_config.json`. Restart the app and use the [workflow instructions](skills/assetswarm/SKILL.md) in the conversation.

## Test the connection

Restart or reload the host if necessary. The user reviews any trust prompts. Ask the agent to run this read-only check.

```text
Call assetswarm_status, then use assetswarm_search to find water shaders.
Show the matching versions, licenses and availability. Do not import or share anything.
```

A successful search can return zero matches. If the tools are missing, use **Check agent setup** in the Windows app to inspect the selected configuration files. This checks the entry format. Confirm tool discovery in the agent itself. Hosted chats without local stdio access cannot connect directly.

## When you start building

Describe a scene to your agent. The skill directs it to search for reusable parts first. During the same task it prepares eligible new outputs, including shaders created alongside downloaded assets, for automatic sharing under the policy you accepted. There is no separate upload request for each file.

Grant file creation access to the dedicated share folder only for approved outputs. Keep credentials, the profile root and private project material out of that directory. The agent can ask `assetswarm_prepare` for a fresh target and required filenames. MCP accepts no arbitrary output paths. The host must support local file creation for this step. The node watches completed slots and does not scan your project. The node enforces rights declarations, import paths, validation, publication eligibility and device settings independently.
