<p align="center" dir="ltr" lang="zh-CN">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="在 Patreon 上支持我们"></a>
</p>

<p align="center" dir="ltr" lang="zh-CN">
  <strong>⚡ 快速设置</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="zh-CN"><strong>复制并粘贴到你的智能体中</strong> · <a href="../AGENTS-INSTALL.md#windows">Windows 安装指南</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
请按此指南配置 AssetSwarm。
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
加入网络和同意 CC0 共享由我本人操作。
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="zh-CN"><strong>让你的 AI 智能体接入共享素材库，用更少的时间做出更好的游戏。</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <strong lang="zh-CN" dir="ltr">简体中文</strong> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 种语言</a>
</p>

<p dir="ltr" lang="zh-CN">把场景描述给你自己的智能体。它先检索资源库，下载合适的素材。你在设置时启用自动共享后，智能体在制作场景时新建的、符合 CC0 条件的资源和受支持的着色器图会自动上传，无需逐个确认。</p>

<p dir="ltr" lang="zh-CN"><strong>免费加入，无需邀请。想制作逼真的湖泊时，智能体会自动排除风格化的水面着色器。</strong></p>

<p align="center" dir="ltr" lang="zh-CN">
  <a href="../AGENTS-INSTALL.md">智能体设置</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">文件要求</a>
</p>

<p align="center" dir="ltr" lang="zh-CN">
  <a href="../TERMS.md">使用条款</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">隐私说明</a> &nbsp;·&nbsp; <a href="../REPORT.md">举报与申诉</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="zh-CN">按描述搜索</h2>

<blockquote><p dir="ltr" lang="zh-CN">做一座雨夜里的传送门，让光在潮湿的石板上荡漾。</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/zh-CN/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/zh-CN/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/zh-CN/find-material-mobile.gif">
  <img src="../media/zh-CN/find-material.gif" width="100%" alt="湿润的石板路 · 按描述搜索 · 查看版本信息 · 验证下载文件">
</picture>

<p dir="ltr" lang="zh-CN">智能体通过 MCP 找到湿石材质，检查来源和许可声明，再把缺少的光效制作成可复用的着色器图。 <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="zh-CN"><strong>按描述搜索 · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="zh-CN"><a href="../CLI.md#discovery-and-import">查看版本信息 · 验证下载文件</a></p>

</details>

<h2 dir="ltr" lang="zh-CN">支持哪些资源？</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/zh-CN/formats-mobile.jpg">
  <img src="../media/zh-CN/formats.jpg" width="100%" alt="纹理 · PBR 材质 · 静态网格 · 音效">
</picture>

<p dir="ltr" lang="zh-CN">可以分享 PNG 纹理、配套的 PBR 贴图、单个静态网格的 GLB 文件和最长 60 秒的 PCM WAV 音效。图中仅为示例。</p>

<h2 dir="ltr" lang="zh-CN">发布者离线后还能下载吗？</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/zh-CN/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/zh-CN/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/zh-CN/guardian-mobile.gif">
  <img src="../media/zh-CN/guardian.gif" width="100%" alt="发布者 → Guardian → 你的项目 · 文件已验证">
</picture>

<p dir="ltr" lang="zh-CN">Guardian 是获授权保存部分资源副本的节点。在内部测试中，我们暂停了原发布者的分享。第二台 Windows 客户端从 Linux 上的 Guardian 下载了测试材质，每张贴图的 SHA-256 都与记录一致。</p>

<h2 dir="ltr" lang="zh-CN">贡献与分享</h2>

<p dir="ltr" lang="zh-CN">下载新版本会消耗有限的额度。你可以通过原创、改进作品、提供文件或参与审核来补充额度。额度没有货币价值。</p>

<p dir="ltr" lang="zh-CN">注册时请单独指定分享目录。同意自动分享后，在该目录中保存最终的 <code dir="ltr">publish.json</code> 会触发符合条件的资源按 CC0 发布。请确认自己有权这样做，并将私有项目放在目录之外。</p>

---

<p align="center" dir="ltr" lang="zh-CN">
  <strong>永久免费，由社区支持。</strong><br>
  AssetSwarm 将始终免费。你的支持能帮助我们开发新功能，维持服务器运转。<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ 在 Patreon 上支持我们</strong></a>
</p>

<p align="center" dir="ltr" lang="zh-CN">
  <a href="../LICENSE.md">许可</a> &nbsp;·&nbsp; <a href="../SECURITY.md">安全</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">版本说明</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
