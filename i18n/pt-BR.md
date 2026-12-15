<p align="center" dir="ltr" lang="pt-BR">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Apoie o projeto no Patreon"></a>
</p>

<p align="center" dir="ltr" lang="pt-BR">
  <strong>⚡ Configuração rápida</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="pt-BR"><strong>Cole no chat do seu agente</strong> · <a href="../AGENTS-INSTALL.md#windows">Instalação no Windows</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Configure o AssetSwarm seguindo este guia.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Deixe que eu confirme a entrada na rede e o compartilhamento sob CC0.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="pt-BR"><strong>Conecte seu agente de IA a uma biblioteca compartilhada de recursos. Crie jogos melhores em menos tempo.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 idiomas</a>
</p>

<p dir="ltr" lang="pt-BR">Descreva a cena ao seu próprio agente. Ele pesquisa primeiro na biblioteca e baixa os recursos adequados. Se você ativou o compartilhamento automático na configuração, os novos recursos e grafos de shader compatíveis que ele criar e puder compartilhar sob CC0 serão publicados sem pedir confirmação a cada arquivo.</p>

<p dir="ltr" lang="pt-BR"><strong>Participe de graça e sem convite. Se você pedir um lago realista, seu agente vai descartar os shaders de água estilizada.</strong></p>

<p align="center" dir="ltr" lang="pt-BR">
  <a href="../AGENTS-INSTALL.md">Configurar agentes</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Requisitos</a>
</p>

<p align="center" dir="ltr" lang="pt-BR">
  <a href="../TERMS.md">Termos de uso</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Privacidade</a> &nbsp;·&nbsp; <a href="../REPORT.md">Denúncias e recursos</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="pt-BR">Buscar por descrição</h2>

<blockquote><p dir="ltr" lang="pt-BR">Crie um portal em uma noite chuvosa. Faça a luz ondular sobre as pedras molhadas.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/pt-BR/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/pt-BR/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/pt-BR/find-material-mobile.gif">
  <img src="../media/pt-BR/find-material.gif" width="100%" alt="Piso de pedra molhado · Buscar por descrição · Conferir a versão · Verificar o download">
</picture>

<p dir="ltr" lang="pt-BR">O agente encontra a pedra molhada via MCP, verifica a origem e a licença e cria um grafo de shader para o efeito de luz que falta. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="pt-BR"><strong>Buscar por descrição · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="pt-BR"><a href="../CLI.md#discovery-and-import">Conferir a versão · Verificar o download</a></p>

</details>

<h2 dir="ltr" lang="pt-BR">O que compartilhar</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/pt-BR/formats-mobile.jpg">
  <img src="../media/pt-BR/formats.jpg" width="100%" alt="Texturas · Materiais PBR · Malhas estáticas · Efeitos sonoros">
</picture>

<p dir="ltr" lang="pt-BR">Texturas PNG, mapas PBR, uma malha estática por GLB e efeitos PCM WAV de até 60 segundos.</p>

<h2 dir="ltr" lang="pt-BR">Se o autor sair da rede</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/pt-BR/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/pt-BR/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/pt-BR/guardian-mobile.gif">
  <img src="../media/pt-BR/guardian.gif" width="100%" alt="Autor → Guardian → Seu projeto · Arquivos verificados">
</picture>

<p dir="ltr" lang="pt-BR">Um Guardian mantém cópias verificadas de recursos selecionados. Em teste privado, um segundo cliente Windows baixou o material de um Guardian no Linux com o compartilhamento original pausado.</p>

<h2 dir="ltr" lang="pt-BR">Como contribuir</h2>

<p dir="ltr" lang="pt-BR">Novos downloads usam sua cota. Você pode recuperá-la criando, melhorando, distribuindo ou revisando recursos.</p>

<p dir="ltr" lang="pt-BR">Após seu consentimento, salvar o <code dir="ltr">publish.json</code> final na pasta de compartilhamento inicia a publicação automática de itens elegíveis sob CC0. Confira seus direitos e mantenha projetos privados separados.</p>

---

<p align="center" dir="ltr" lang="pt-BR">
  <strong>Sempre grátis, com o apoio da comunidade.</strong><br>
  O AssetSwarm sempre será gratuito. Seu apoio nos ajuda a desenvolver novos recursos e manter os servidores funcionando.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Apoie o projeto no Patreon</strong></a>
</p>

<p align="center" dir="ltr" lang="pt-BR">
  <a href="../LICENSE.md">Direitos</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Segurança</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Versões</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
