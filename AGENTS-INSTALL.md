# Agent integration

**Windows client pending.** The shared network accepted free, invitation-free sign-ups in testing. The Windows package has passed upload validation and has been submitted for Microsoft Store certification. The installer is not yet public. [Follow releases](https://github.com/AssetSwarm/AssetSwarm/releases) for the official installer. These steps assume an installed client.

1. **Join the network.** Verify the client, choose a project and review the dedicated sharing folder during [enrollment](CLI.md#enrollment). Start the node if it is offline.
2. **Connect your own agent.** Choose a host below, copy the skill and register the local MCP connection. Confirm the connection with a status check.
3. **Describe a scene.** Try “Find an animated water shader for a moonlit lagoon. Inspect the license and show me the matching versions.” Choose a version to test before enabling any broader workflow.

The developer describes a scene to their own agent. The installed skill directs it to search for each part, reuse suitable versions and prepare every eligible new contribution during the same task. This includes shaders created alongside downloaded assets. No separate upload request is needed after enrollment.

Grant the host's creation tools access to the dedicated share directory only for approved outputs. Keep credentials, the profile root and private project material out of that directory. The agent can ask `assetswarm_prepare` for a fresh target and the required filenames. MCP itself accepts no arbitrary output paths. The host must support local file creation to complete this step. The node watches only completed slots and does not scan the project.

Install a verified binary first, complete enrollment and start the independent node. Pin the absolute path of your trusted executable in place of the command name in the samples. Use the same OS account and home as the node. For a custom home, put "--home", the absolute directory and "mcp" in that order in args. Merge individual entries with existing config. Do not overwrite user configuration.

| Host | Skill folder in project | MCP stdio |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/mcp) | .agents/skills/assetswarm | Merge adapters/codex/config.toml with your trusted config or use `codex mcp add assetswarm -- assetswarm mcp` |
| [Claude Code](https://code.claude.com/docs/en/mcp) | [.claude/skills/assetswarm](https://code.claude.com/docs/en/skills) | Merge adapters/claude/.mcp.json into your project .mcp.json and approve the project server or use `claude mcp add --transport stdio assetswarm -- assetswarm mcp` |
| [Google Antigravity](https://antigravity.google/docs/cli/mcp/) | [.agents/skills/assetswarm](https://antigravity.google/docs/commands/learn/) | Merge adapters/antigravity/mcp_config.json into .agents/mcp_config.json and reload MCP |
| Claude Desktop with local MCP support | Use the workflow instructions in the conversation | Merge the mcpServers entry from the Claude adapter into claude_desktop_config.json and restart |

In the Windows manager, use **Check agent setup** and select the local adapter configuration files to inspect. Only the selected files are read. The manager shows whether an AssetSwarm entry matches a known configuration shape. Confirm the actual MCP connection and any trust prompts in the agent.

Copy the complete skills/assetswarm directory including references to the target folder. For Codex user scope use ~/.agents/skills. Confirm tool discovery with assetswarm_status and a read-only search before sharing. Host trust prompts and tool approvals still apply. Hosted chat sessions without a supported local connection cannot open stdio. No public bridge is exposed. Skill selection and search-before-generation depend on the host. The node enforces rights declarations, import paths, validation, publication eligibility and device settings independently. Closing a host only closes its stdio adapter.
