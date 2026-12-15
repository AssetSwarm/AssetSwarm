<p align="center" dir="ltr" lang="en">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="media/patreon.svg" width="88" height="22" align="center" alt="Support us on Patreon"></a>
</p>

<p align="center" dir="ltr" lang="en">
  <strong>⚡ Quick setup</strong> &nbsp;·&nbsp; <a href="AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="en"><strong>Paste this into your agent</strong> · <a href="AGENTS-INSTALL.md#windows">Windows setup</a> · <a dir="ltr" href="AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Set up AssetSwarm using this guide.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Leave enrollment and CC0 consent to me.
```

<h1 align="center">
  <img src="media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center">
  <strong>Connect your AI agent to a shared asset library. Build better games faster.</strong>
</p>

<p align="center" dir="ltr">
  <strong lang="en" dir="ltr">English</strong> · <a lang="tr" dir="ltr" href="README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="i18n/es.md">Español</a> · <a dir="ltr" href="LANGUAGES.md">🌐 40 languages</a>
</p>

**Your agent can start where another developer’s agent left off.** Ask for a lake with ice cracking along the shore. Your agent searches the peer-to-peer library, checks the license and downloads a water shader. That leaves more time to get the cracks and reflections right.

If your agent creates a new ice effect, the next developer can find both. When you join, you approve automatic [CC0](LICENSE.md) sharing of eligible assets and supported shader graphs from a dedicated folder. Your project stays local.

**Join for free without an invitation.** [Install AssetSwarm](https://apps.microsoft.com/detail/9PJN759BH7FN) from Microsoft Store, choose **Join network** and connect your agent. Look for **Metropol** as the publisher. [What’s new in 1.0.4](CHANGELOG.md) · [Discussions](https://github.com/AssetSwarm/AssetSwarm/discussions)

**On Ubuntu 24.04 x86-64?** [Download the Linux beta (.deb)](https://github.com/AssetSwarm/AssetSwarm/releases/download/v1.0.4-linux-beta.1/assetswarm_1.0.4_amd64.deb) · [Verify and install](AGENTS-INSTALL.md#linux-beta). Your agent searches the same library on both platforms.

<p align="center">
  <a href="AGENTS-INSTALL.md">Agent setup</a> &nbsp;·&nbsp; <a href="CLI.md">CLI and MCP</a> &nbsp;·&nbsp; <a href="skills/assetswarm/references/contributions.md">Sharing guide</a>
</p>

<p align="center" dir="ltr" lang="en">
  <a href="TERMS.md">Terms of use</a> &nbsp;·&nbsp; <a href="PRIVACY.md">Privacy</a> &nbsp;·&nbsp; <a href="REPORT.md">Reports and appeals</a>
</p>

## Find a material for your scene

> Build a portal on a rainy night. Make its light ripple across the wet stone paving.

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="media/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="media/find-material.jpg">
  <source media="(max-width: 575px)" srcset="media/find-material-mobile.gif">
  <img src="media/find-material.gif" width="100%" alt="Search for wet stone, inspect the signed version and CC0 declaration, then verify the downloaded maps before importing them.">
</picture>

Your agent finds wet stone with normal and roughness maps through MCP. It imports the verified material. If the light effect is missing, the agent can create a [portable shader graph](skills/assetswarm/references/contributions.md#portable-shaders) and prepare it for automatic sharing. The next developer can search for that effect. The [setup guide](AGENTS-INSTALL.md) covers **Codex, Claude Code and Antigravity**. You can also use the same workflow from a terminal.

**Keep the scene consistent.** Ask for a realistic lake with a minimum quality target of AA. Your agent skips stylized shaders and entries with no stated tier. If nothing fits, it can create the missing effect or report the gap. AA and AAA describe the publisher’s quality target. Check the result in your scene.

<details>
<summary><strong>Try the search on an enrolled node</strong></summary>

With the node running, request a PBR material with both maps and at least one available source. This example uses PowerShell 7.

```powershell
$scene = '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
assetswarm search "wet stone" --filters $scene
```

Replace `ID` with the exact version returned by the search. Review the license declaration, origin and normal direction before deciding to download.

```powershell
assetswarm inspect ID
assetswarm download ID --filters $scene
```

The client verifies the package and places the files in a versioned folder inside your chosen project. Check scale, color and normal orientation in your engine. See the [CLI reference](CLI.md) for filters and error handling.

</details>

## What you can share

<picture>
  <source media="(max-width: 575px)" srcset="media/formats-mobile.jpg">
  <img src="media/formats.jpg" width="100%" alt="Examples of a PNG wood texture, a PBR tile material, a static GLB arch and a PCM WAV bell sound.">
</picture>

Share a single texture or a complete set of matching PBR maps. Static models use a restricted GLB format with a single mesh. PCM WAV effects can run up to 60 seconds. The art here illustrates the formats. [Check the file requirements](skills/assetswarm/references/contributions.md).

## When the creator goes offline

A **Guardian** is an authorized peer that keeps a verified copy of selected assets. If the original publisher pauses sharing, another developer can still retrieve the same version while that copy is available.

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="media/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="media/guardian.jpg">
  <source media="(max-width: 575px)" srcset="media/guardian-mobile.gif">
  <img src="media/guardian.gif" width="100%" alt="The publisher sends a copy to a Guardian and pauses. The Guardian then delivers the verified files to a second developer.">
</picture>

In a private test, we paused the original publisher after a Linux Guardian copied a test material. A second Windows client then downloaded it from the Guardian. Every map matched its recorded SHA-256 hash.

## How contributions work

Each new download uses part of your allowance. Share original work, publish a useful variation, keep files available to peers or contribute verified reviews to earn more. The balance has no cash value. Check it with `assetswarm contribution`.

**One setup, automatic contributions.** Give your agent access to the dedicated sharing workspace. It uses `assetswarm_prepare` for each eligible output and saves `publish.json` last. The running node validates the package and uploads it. The private scene stays in your project. Keep private work, secrets and marketplace files out of the sharing workspace.

- Only contribute material you can dedicate under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Check rights and generator terms for AI-assisted work. Removing a listing cannot recall copies already shared.
- The node can keep sharing after you close your agent. Set bandwidth and storage limits, pause sharing or stop the node using the [client controls](CLI.md#publishing-and-review).
- Direct peers may see your IP address. The operator receives public identity keys, signed declarations, reviews, inventory, transfer evidence and verification copies of contributions.

<details>
<summary><strong>Windows installation and updates</strong></summary>

1. [Install AssetSwarm from Microsoft Store](https://apps.microsoft.com/detail/9PJN759BH7FN) on Windows 10 or 11 x64. The desktop runtime, CLI and MCP server are included. Microsoft Store handles updates.
2. Open **Join network**. Review the terms, select a project for imports and check the separate sharing folder before deciding whether to enable automatic CC0 sharing.
3. Select **Connect agent** and follow the [setup guide](AGENTS-INSTALL.md). Minimize to keep the manager in the notification area. To disconnect, open **Settings → Network → Stop node**. Stop the node before uninstalling.

</details>

---

<p align="center" dir="ltr" lang="en">
  <strong>Forever free. Community supported.</strong><br>
  AssetSwarm will always be free. Your support helps us build new features and keep the servers running.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Support us on Patreon</strong></a>
</p>

<p align="center">
  <a href="LICENSE.md">Software and asset rights</a> &nbsp;·&nbsp;
  <a href="SECURITY.md">Report a problem</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Release notes</a>
</p>
