<p align="center" dir="ltr" lang="zh-TW">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="在 Patreon 上支持我們"></a>
</p>

<p align="center" dir="ltr" lang="zh-TW">
  <strong>⚡ 快速設定</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="zh-TW"><strong>貼到你的 AI 代理程式</strong> · <a href="../AGENTS-INSTALL.md#windows">Windows 安裝指南</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
請依照這份指南設定 AssetSwarm。
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
加入網路和同意 CC0 分享由我本人操作。
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="zh-TW"><strong>讓你的 AI 代理連上共享素材庫，用更少的時間做出更好的遊戲。</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 種語言</a>
</p>

<p dir="ltr" lang="zh-TW">把場景描述給自己的 AI 代理。它會先搜尋資源庫，下載合適的素材。在設定時啟用自動分享後，製作過程中新建立、符合 CC0 條件的素材與支援的著色器節點圖會自動上傳，無須逐一確認。</p>

<p dir="ltr" lang="zh-TW"><strong>免費加入，無須邀請。當你想製作寫實的湖泊時，智慧代理會自動排除風格化的水面著色器。</strong></p>

<p align="center" dir="ltr" lang="zh-TW">
  <a href="../AGENTS-INSTALL.md">代理設定</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">檔案規格</a>
</p>

<p align="center" dir="ltr" lang="zh-TW">
  <a href="../TERMS.md">使用條款</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">隱私權說明</a> &nbsp;·&nbsp; <a href="../REPORT.md">檢舉與申訴</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="zh-TW">依描述搜尋</h2>

<blockquote><p dir="ltr" lang="zh-TW">做一座雨夜中的傳送門，讓光在濕潤的石板上泛起漣漪。</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/zh-TW/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/zh-TW/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/zh-TW/find-material-mobile.gif">
  <img src="../media/zh-TW/find-material.gif" width="100%" alt="濕潤的石板路 · 依描述搜尋 · 查看版本資訊 · 驗證下載檔案">
</picture>

<p dir="ltr" lang="zh-TW">代理透過 MCP 找到濕石材質，檢查來源和授權聲明，再把缺少的光效製作成可重用的著色器節點圖。 <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="zh-TW"><strong>依描述搜尋 · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="zh-TW"><a href="../CLI.md#discovery-and-import">查看版本資訊 · 驗證下載檔案</a></p>

</details>

<h2 dir="ltr" lang="zh-TW">可以分享什麼？</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/zh-TW/formats-mobile.jpg">
  <img src="../media/zh-TW/formats.jpg" width="100%" alt="紋理 · PBR 材質 · 靜態網格 · 音效">
</picture>

<p dir="ltr" lang="zh-TW">支援 PNG 紋理、成套的 PBR 貼圖、只有一個靜態網格的 GLB，以及最長 60 秒的 PCM WAV 音效。圖中為示意素材。</p>

<h2 dir="ltr" lang="zh-TW">發布者離線後呢？</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/zh-TW/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/zh-TW/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/zh-TW/guardian-mobile.gif">
  <img src="../media/zh-TW/guardian.gif" width="100%" alt="發布者 → Guardian → 你的專案 · 檔案已驗證">
</picture>

<p dir="ltr" lang="zh-TW">Guardian 是獲准保留特定素材副本的節點。封閉測試中，原發布者暫停分享後，另一個 Windows 用戶端從 Linux 上的 Guardian 取得測試材質。每張貼圖的 SHA-256 都與紀錄相符。</p>

<h2 dir="ltr" lang="zh-TW">貢獻與分享</h2>

<p dir="ltr" lang="zh-TW">下載新版本會消耗額度。原創、改作、提供檔案或協助審查都能補充額度。額度沒有金錢價值。</p>

<p dir="ltr" lang="zh-TW">註冊時請另設分享資料夾。同意自動分享後，將定稿的 <code dir="ltr">publish.json</code> 存入該資料夾會觸發符合條件的素材以 CC0 發布。請先確認權利，並將私人專案留在資料夾外。</p>

---

<p align="center" dir="ltr" lang="zh-TW">
  <strong>永久免費，由社群支持。</strong><br>
  AssetSwarm 將一直免費開放使用。你的支持能幫助我們開發新功能，維持伺服器運作。<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ 在 Patreon 上支持我們</strong></a>
</p>

<p align="center" dir="ltr" lang="zh-TW">
  <a href="../LICENSE.md">授權</a> &nbsp;·&nbsp; <a href="../SECURITY.md">安全性</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">版本資訊</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
