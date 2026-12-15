<p align="center" dir="ltr" lang="hi">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Patreon पर हमारा सहयोग करें"></a>
</p>

<p align="center" dir="ltr" lang="hi">
  <strong>⚡ त्वरित सेटअप</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="hi"><strong>इसे अपने एजेंट की चैट में पेस्ट करें</strong> · <a href="../AGENTS-INSTALL.md#windows">Windows पर इंस्टॉल करें</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
इस गाइड के अनुसार AssetSwarm सेट अप करो।
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
नेटवर्क से जुड़ने और CC0 के तहत साझा करने की सहमति मैं खुद दूँगा।
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="hi"><strong>अपने एआई एजेंट को गेम एसेट की साझा लाइब्रेरी से जोड़ें। कम समय में बेहतर गेम बनाएँ।</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 भाषाएँ</a>
</p>

<p dir="ltr" lang="hi">अपने एजेंट को दृश्य बताएँ। वह पहले लाइब्रेरी में खोजकर सही एसेट डाउनलोड करता है। सेटअप के समय ऑटो शेयरिंग चालू करने पर काम के दौरान बनाए गए नए एसेट और समर्थित शेडर ग्राफ़, जिन्हें CC0 के तहत साझा कर सकते हैं, दोबारा पूछे बिना अपलोड हो जाते हैं।</p>

<p dir="ltr" lang="hi"><strong>बिना निमंत्रण के मुफ़्त में जुड़ें। अगर आप असली जैसी झील चाहते हैं, तो आपका एजेंट कार्टून शैली वाले पानी के शेडर छोड़ देता है।</strong></p>

<p align="center" dir="ltr" lang="hi">
  <a href="../AGENTS-INSTALL.md">एजेंट सेटअप</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">फ़ाइल नियम</a>
</p>

<p align="center" dir="ltr" lang="hi">
  <a href="../TERMS.md">उपयोग की शर्तें</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">गोपनीयता</a> &nbsp;·&nbsp; <a href="../REPORT.md">शिकायत और अपील</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="hi">विवरण से खोजें</h2>

<blockquote><p dir="ltr" lang="hi">बरसात की रात में एक पोर्टल बनाओ। उसकी रोशनी गीले पत्थरों पर लहराए।</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/hi/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/hi/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/hi/find-material-mobile.gif">
  <img src="../media/hi/find-material.gif" width="100%" alt="गीला पत्थर का रास्ता · विवरण से खोजें · संस्करण देखें · डाउनलोड जाँचें">
</picture>

<p dir="ltr" lang="hi">एजेंट MCP से गीले पत्थर का मटेरियल ढूँढता है, स्रोत और लाइसेंस जाँचता है और रोशनी के लिए शेडर ग्राफ़ बनाता है। <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="hi"><strong>विवरण से खोजें · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="hi"><a href="../CLI.md#discovery-and-import">संस्करण देखें · डाउनलोड जाँचें</a></p>

</details>

<h2 dir="ltr" lang="hi">समर्थित फ़ाइलें</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/hi/formats-mobile.jpg">
  <img src="../media/hi/formats.jpg" width="100%" alt="टेक्सचर · PBR सामग्री · स्थिर मेश · ध्वनि प्रभाव">
</picture>

<p dir="ltr" lang="hi">PNG टेक्सचर, PBR मैप, प्रति GLB एक स्थिर मेश और 60 सेकंड तक के PCM WAV प्रभाव।</p>

<h2 dir="ltr" lang="hi">जब रचनाकार ऑफ़लाइन हो</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/hi/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/hi/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/hi/guardian-mobile.gif">
  <img src="../media/hi/guardian.gif" width="100%" alt="प्रकाशक → Guardian → आपका प्रोजेक्ट · फ़ाइलें सत्यापित">
</picture>

<p dir="ltr" lang="hi">Guardian चुनिंदा फ़ाइलों की जाँची हुई कॉपी रखता है। निजी परीक्षण में मूल साझाकरण रोकने पर भी दूसरे Windows क्लाइंट ने Linux के Guardian से सामग्री डाउनलोड की।</p>

<h2 dir="ltr" lang="hi">योगदान</h2>

<p dir="ltr" lang="hi">डाउनलोड से कोटा घटता है। सामग्री बनाकर, सुधारकर, साझा करके या जाँचकर इसे बढ़ाएँ।</p>

<p dir="ltr" lang="hi">सहमति के बाद साझा फ़ोल्डर में अंतिम <code dir="ltr">publish.json</code> सहेजने से पात्र सामग्री CC0 के तहत अपने आप प्रकाशित होती है। अधिकार जाँचें और निजी प्रोजेक्ट अलग रखें।</p>

---

<p align="center" dir="ltr" lang="hi">
  <strong>हमेशा मुफ़्त, समुदाय के सहयोग से।</strong><br>
  AssetSwarm हमेशा मुफ़्त रहेगा। आपके सहयोग से हम नई सुविधाएँ विकसित कर पाते हैं और सर्वर चालू रख पाते हैं।<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Patreon पर हमारा सहयोग करें</strong></a>
</p>

<p align="center" dir="ltr" lang="hi">
  <a href="../LICENSE.md">अधिकार</a> &nbsp;·&nbsp; <a href="../SECURITY.md">सुरक्षा</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">संस्करण</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
