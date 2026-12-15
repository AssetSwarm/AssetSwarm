<p align="center" dir="ltr" lang="ja">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Patreon で支援する"></a>
</p>

<p align="center" dir="ltr" lang="ja">
  <strong>⚡ クイック設定</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="ja"><strong>エージェントのチャットに貼り付ける</strong> · <a href="../AGENTS-INSTALL.md#windows">Windows へのインストール</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
このガイドに従って AssetSwarm を設定してください。
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
ネットワークへの参加と CC0 共有への同意は私が行います。
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="ja"><strong>自分の AI エージェントを共有アセットライブラリに接続して、より短い時間で、より良いゲームを作ろう。</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 言語</a>
</p>

<p dir="ltr" lang="ja">自分のエージェントにシーンを伝えます。エージェントはまずライブラリを検索し、適した素材をダウンロードします。初期設定で自動共有を有効にすると、作業中に新しく作った素材や対応形式のシェーダーグラフのうち、CC0 で共有できるものは個別の確認なしで公開されます。</p>

<p dir="ltr" lang="ja"><strong>招待不要で無料で参加できます。リアルな湖を作りたいと伝えると、エージェントはアニメ調の水面シェーダーを候補から外します。</strong></p>

<p align="center" dir="ltr" lang="ja">
  <a href="../AGENTS-INSTALL.md">エージェント設定</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">ファイル要件</a>
</p>

<p align="center" dir="ltr" lang="ja">
  <a href="../TERMS.md">利用規約</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">プライバシー</a> &nbsp;·&nbsp; <a href="../REPORT.md">報告と異議申し立て</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="ja">説明から探す</h2>

<blockquote><p dir="ltr" lang="ja">雨の夜に光る門を作って。濡れた石畳の上で光が揺れるようにして。</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/ja/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/ja/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/ja/find-material-mobile.gif">
  <img src="../media/ja/find-material.gif" width="100%" alt="濡れた石畳 · 説明から探す · バージョンを確認 · ダウンロードを検証">
</picture>

<p dir="ltr" lang="ja">エージェントは MCP で濡れた石の素材を探し、出所とライセンスを確認してから、足りない光の効果をシェーダーグラフで作ります。 <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="ja"><strong>説明から探す · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="ja"><a href="../CLI.md#discovery-and-import">バージョンを確認 · ダウンロードを検証</a></p>

</details>

<h2 dir="ltr" lang="ja">共有できる形式</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/ja/formats-mobile.jpg">
  <img src="../media/ja/formats.jpg" width="100%" alt="テクスチャ · PBR マテリアル · 静的メッシュ · 効果音">
</picture>

<p dir="ltr" lang="ja">PNG テクスチャ、PBR マップ一式、静的メッシュが 1 つの GLB、最長 60 秒の PCM WAV 効果音に対応しています。</p>

<h2 dir="ltr" lang="ja">公開者がオフラインになったら</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/ja/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/ja/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/ja/guardian-mobile.gif">
  <img src="../media/ja/guardian.gif" width="100%" alt="公開者 → Guardian → プロジェクト · ファイルを検証済み">
</picture>

<p dir="ltr" lang="ja">Guardian は選ばれた素材の検証済みコピーを保持します。非公開テストでは元の共有を一時停止した後、別の Windows クライアントが Linux 上の Guardian から素材を取得しました。</p>

<h2 dir="ltr" lang="ja">貢献のしくみ</h2>

<p dir="ltr" lang="ja">新しいダウンロードには利用枠を使います。制作、改良、配信、審査への協力で利用枠を補充できます。</p>

<p dir="ltr" lang="ja">自動公開に同意した後、共有専用フォルダーに完成した <code dir="ltr">publish.json</code> を保存すると、対象の素材が CC0 で公開されます。権利を確認し、非公開のプロジェクトは別に保管してください。</p>

---

<p align="center" dir="ltr" lang="ja">
  <strong>コミュニティの支えで、これからも無料。</strong><br>
  AssetSwarm は今後も無料で使えます。皆さんのご支援が、新機能の開発やサーバーの運営に役立ちます。<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Patreon で支援する</strong></a>
</p>

<p align="center" dir="ltr" lang="ja">
  <a href="../LICENSE.md">権利</a> &nbsp;·&nbsp; <a href="../SECURITY.md">セキュリティ</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">リリース情報</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
