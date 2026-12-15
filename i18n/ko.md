<p align="center" dir="ltr" lang="ko">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Patreon에서 후원하기"></a>
</p>

<p align="center" dir="ltr" lang="ko">
  <strong>⚡ 빠른 설정</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="ko"><strong>에이전트 채팅에 붙여넣으세요</strong> · <a href="../AGENTS-INSTALL.md#windows">Windows 설치 방법</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
이 안내에 따라 AssetSwarm을 설정해 줘.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
네트워크 가입과 CC0 공유 동의는 내가 직접 할게.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="ko"><strong>내 AI 에이전트를 공유 에셋 라이브러리에 연결해 더 좋은 게임을 더 빠르게 만드세요.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40개 언어</a>
</p>

<p dir="ltr" lang="ko">자신의 에이전트에게 장면을 설명하세요. 에이전트가 먼저 라이브러리를 검색해 알맞은 에셋을 내려받습니다. 초기 설정에서 자동 공유를 켜면 작업 중 새로 만든 에셋과 지원되는 셰이더 그래프 중 CC0로 공유할 수 있는 항목이 개별 확인 없이 자동으로 올라갑니다.</p>

<p dir="ltr" lang="ko"><strong>초대 없이 무료로 참여하세요. 사실적인 호수를 요청하면 에이전트가 만화풍 물 셰이더를 후보에서 제외합니다.</strong></p>

<p align="center" dir="ltr" lang="ko">
  <a href="../AGENTS-INSTALL.md">에이전트 설정</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">파일 요건</a>
</p>

<p align="center" dir="ltr" lang="ko">
  <a href="../TERMS.md">이용약관</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">개인정보 처리방침</a> &nbsp;·&nbsp; <a href="../REPORT.md">신고 및 이의 제기</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="ko">설명으로 검색</h2>

<blockquote><p dir="ltr" lang="ko">비 오는 밤의 포털을 만들고 젖은 돌바닥 위로 빛이 일렁이게 해 줘.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/ko/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/ko/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/ko/find-material-mobile.gif">
  <img src="../media/ko/find-material.gif" width="100%" alt="비에 젖은 돌길 · 설명으로 검색 · 버전 확인 · 다운로드 검증">
</picture>

<p dir="ltr" lang="ko">에이전트는 MCP로 젖은 돌 재질을 찾고 출처와 라이선스를 확인한 다음 부족한 빛 효과를 셰이더 그래프로 만듭니다. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="ko"><strong>설명으로 검색 · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="ko"><a href="../CLI.md#discovery-and-import">버전 확인 · 다운로드 검증</a></p>

</details>

<h2 dir="ltr" lang="ko">공유 가능한 형식</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/ko/formats-mobile.jpg">
  <img src="../media/ko/formats.jpg" width="100%" alt="텍스처 · PBR 재질 · 정적 메시 · 효과음">
</picture>

<p dir="ltr" lang="ko">PNG 텍스처, PBR 맵 세트, 정적 메시 하나를 담은 GLB와 60초 이하의 PCM WAV 효과음을 지원합니다.</p>

<h2 dir="ltr" lang="ko">게시자가 접속을 종료하면</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/ko/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/ko/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/ko/guardian-mobile.gif">
  <img src="../media/ko/guardian.gif" width="100%" alt="게시자 → Guardian → 내 프로젝트 · 파일 검증 완료">
</picture>

<p dir="ltr" lang="ko">Guardian은 일부 에셋의 검증된 사본을 보관합니다. 비공개 테스트에서 원래 게시자의 공유를 멈춘 뒤 다른 Windows 클라이언트가 Linux의 Guardian에서 재질을 내려받았습니다.</p>

<h2 dir="ltr" lang="ko">기여하는 방법</h2>

<p dir="ltr" lang="ko">새 다운로드에는 한도가 적용됩니다. 에셋 제작, 개선, 공유 또는 검토에 참여하면 한도를 보충할 수 있습니다.</p>

<p dir="ltr" lang="ko">자동 공개에 동의한 뒤 공유 전용 폴더에 최종 <code dir="ltr">publish.json</code>을 저장하면 조건에 맞는 에셋이 CC0로 공개됩니다. 권리를 확인하고 비공개 프로젝트는 별도로 보관하세요.</p>

---

<p align="center" dir="ltr" lang="ko">
  <strong>커뮤니티의 후원으로 언제나 무료입니다.</strong><br>
  AssetSwarm은 앞으로도 무료로 이용할 수 있습니다. 여러분의 후원은 새로운 기능을 개발하고 서버를 운영하는 데 큰 힘이 됩니다.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Patreon에서 후원하기</strong></a>
</p>

<p align="center" dir="ltr" lang="ko">
  <a href="../LICENSE.md">권리</a> &nbsp;·&nbsp; <a href="../SECURITY.md">보안</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">릴리스 노트</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
