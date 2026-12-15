# Connect your agent to AssetSwarm

[Windows](#windows) · [Linux beta](#linux-beta) · [Codex](#codex) · [Claude Code](#claude-code) · [Antigravity](#antigravity) · [Claude Desktop](#claude-desktop) · [Test the connection](#test-the-connection)

## Windows

**[Get AssetSwarm from Microsoft Store](https://apps.microsoft.com/detail/9PJN759BH7FN)** · Windows 10/11 x64 · Publisher **Metropol** · Free

The Store package includes the desktop app, the `assetswarm` command and the local MCP server. Microsoft Store handles updates. [Release notes](CHANGELOG.md)

If you prefer PowerShell, you can install the same listing with WinGet. Review any prompts from Microsoft yourself.

```powershell
winget install --id 9PJN759BH7FN --exact --source msstore
```

Joining is free. You don't need an invitation, a subscription or an AssetSwarm password. The desktop app registers a device identity. Your AI agent and its service are separate.

1. After installation, open **AssetSwarm** from Start and choose **Join network**. Review the [participation terms](TERMS.md) and [privacy notice](PRIVACY.md).
2. Choose the project that receives imports. Review the separate sharing folder. Joining requires your approval for automatic [CC0 sharing](LICENSE.md) of eligible work in that folder. Others may keep public copies permanently. Keep private work and third-party packs outside that folder.
3. Once connected, choose **Connect agent** for the MCP configuration or follow the instructions below. On later launches the node starts automatically and keeps your pause setting. Minimizing hides the window in the notification area. To disconnect, choose **Settings → Network → Stop node**.

## Linux beta

**[Download the Ubuntu 24.04 x86-64 package](https://github.com/AssetSwarm/AssetSwarm/releases/download/v1.0.4-linux-beta.1/assetswarm_1.0.4_amd64.deb)** · [Release files and notes](https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1)

The package includes the GTK desktop app, the CLI and the local MCP server. It connects to the same library as the Windows client. This build targets Ubuntu 24.04 on amd64. Other distributions, ARM devices and native GNOME, KDE and Wayland sessions have not been verified.

### Verify the package

From the download folder, check the package against the expected SHA-256 digest. Stop if the command does not report `OK`.

```bash
echo '7d2c3f324a3ecc89367e7c7e33b70586ecb385820cf2f544352c72e2a1067729  assetswarm_1.0.4_amd64.deb' | sha256sum -c -
```

For OpenPGP verification, download `assetswarm-linux.asc` and `assetswarm_1.0.4_amd64.deb.asc` from the same release into a clean folder with the package. The Linux release key fingerprint is `CE78B1365120A98814C63227C878E8484CDD06EA`. Compare the displayed fingerprint before trusting the signature. Stop on a mismatch or a failed signature check.

```bash
gpg --dearmor -o assetswarm-linux.gpg assetswarm-linux.asc
gpg --show-keys --fingerprint assetswarm-linux.asc
gpgv --keyring ./assetswarm-linux.gpg assetswarm_1.0.4_amd64.deb.asc assetswarm_1.0.4_amd64.deb
```

### Install and connect

```bash
sudo apt install ./assetswarm_1.0.4_amd64.deb
```

1. Open **AssetSwarm** from the app menu or run `assetswarm-manager` as your usual desktop user. You can preview enrollment with `assetswarm join --preview` before joining.
2. Choose **Join network** and review the [terms](TERMS.md) and [privacy notice](PRIVACY.md). Select a project for imports. Joining requires your approval for automatic CC0 sharing of eligible content from a separate folder. Keep private work and third-party files out of that folder. Others can retain copies permanently.
3. Choose **Connect agent**. For manual configuration, use `/usr/bin/assetswarm` as the executable and `mcp` as the argument. Check the connection with `assetswarm doctor`.

If a tray host is unavailable, the window minimizes normally. Closing the window can leave the node running. Use **Settings → Stop node** to disconnect. If the system cannot determine battery or network status, transfers may pause. Check your preferences in Settings.

Install updates manually from [GitHub Releases](https://github.com/AssetSwarm/AssetSwarm/releases). To uninstall, stop the node and run `sudo apt remove assetswarm`. Your project and local profile remain on disk.

## Setup instructions for the agent

1. Check for a trusted installation with `assetswarm doctor` and confirm that the node is enrolled and running. If the app is missing, show the applicable [Windows Store listing](https://apps.microsoft.com/detail/9PJN759BH7FN) or [Ubuntu 24.04 x86-64 beta instructions](#linux-beta). For a missing command, check the Windows app execution alias or the Linux path `/usr/bin/assetswarm`. Never install an unofficial binary. Wait for the user to complete enrollment in the app. Never accept terms or sharing on their behalf. Respect a paused or stopped node.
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
Call assetswarm_status, then call assetswarm_search with query "water" and
filters {"category":"shader","style":"stylized","shader_type":"water"}.
Show matching IDs, licenses and availability. Do not import or share anything.
```

A successful search can return zero matches. If the tools are missing, use **Check agent setup** in the Windows app to inspect the selected configuration files. This checks the entry format. Confirm tool discovery in the agent itself. Hosted chats without local stdio access cannot connect directly.

## When you start building

Describe the scene and its art direction. The [skill](skills/assetswarm/SKILL.md) instructs the agent to apply the same [style and quality filters](CLI.md#discovery-and-import) at search and download. If no version fits, the agent can create the missing part or report the gap. It prepares eligible new work for automatic sharing under the policy you accepted.

Grant file creation access to the dedicated share folder only for approved outputs. Keep credentials, the profile root and private project material out of that directory. The agent can ask `assetswarm_prepare` for a fresh target and required filenames. MCP accepts no arbitrary output paths. The host must support local file creation for this step. The node watches completed slots and does not scan your project. The node enforces rights declarations, import paths, validation, publication eligibility and device settings independently.
