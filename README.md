<div align="center">

# Rodrigo S. Santos
**Senior Software Engineer • Full-Stack Developer • Open-Source Creator**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rodrigo-santos-06380b2a)
[![npm](https://img.shields.io/badge/npm-@rssbr-CB3837?style=flat-square&logo=npm&logoColor=white)](https://www.npmjs.com/org/rssbr)
[![Email](https://img.shields.io/badge/Email-rodrigoss.br%40gmail.com-16a34a?style=flat-square&logo=gmail&logoColor=white)](mailto:rodrigoss.br@gmail.com)
[![Location](https://img.shields.io/badge/Imb%C3%A9%2C%20RS-Brasil-2563eb?style=flat-square&logo=googlemaps&logoColor=white)](https://github.com/rodrigossbr)

</div>

---

### 👨‍💻 Sobre Mim

Sou Bacharel em Ciência da Computação pela **Unisinos** e **Engenheiro de Software Sênior** com quase **17 anos de experiência** no desenvolvimento de aplicações corporativas, APIs, front-ends complexos e sistemas distribuídos.

Ao longo da minha carreira, atuei diretamente na construção, evolução e sustentação de software para grandes organizações nos setores público, financeiro, industrial e de varejo — incluindo **Petrobras, Grupo Pão de Açúcar, Sefaz-RS (PROCERGS), CNJ (PJe), AGCO, KPMG, Prosegur, TicketLog, Arezzo, Odebrecht, Lojas Renner e FEPAM**.

Minha abordagem de desenvolvimento é guiada pelo pragmatismo: **código limpo, arquitetura sustentável, integração eficiente com sistemas legados e entregas que resolvem problemas reais sem complexidade desnecessária.** No tempo livre, dedico-me ao desenvolvimento de bibliotecas e ferramentas open-source sob o escopo `@rssbr`.

---

### 🏗️ Projetos Open-Source em Destaque

| Projeto | Descrição | Links | Stack Principal |
| :--- | :--- | :--- | :--- |
| **[rss-doc-generator](https://github.com/rodrigossbr/rss-doc-generator)** | Plataforma full-stack multiformato para gestão de templates e geração dinâmica de documentos (DOCX, ODT, PDF, PDF/A-2b, PDF/UA, XLSX, ODS, HTML, XML, CSV e TXT). | [Demo](https://rodrigossbr.github.io/rss-doc-generator/?lang=pt) • [Swagger](https://rss-doc-generator-api-906174670519.us-central1.run.app/swagger-ui.html) | `Java 26` `Spring Boot 4` `Angular 22` `MongoDB GridFS` `Gotenberg` |
| **[rss-notification-engine](https://github.com/rodrigossbr/rss-notification-engine)** | Hub assíncrono multi-canal (E-mail, Push, WhatsApp e SMS) com filas RabbitMQ (retry/DLQ), provedores no MongoDB criptografados em AES-256-GCM, webhooks de retorno e painel web *(em desenvolvimento ativo)*. | [Demo](https://rodrigossbr.github.io/rss-notification-engine/?lang=pt) • [Swagger](https://rss-notification-engine-api-1000213971451.us-central1.run.app/swagger-ui.html) | `Java 26` `Spring Boot 4` `RabbitMQ` `MongoDB` `Flutter Web` |
| **[rss-angular-libs](https://github.com/rodrigossbr/rss-angular-libs)** | Suíte open-source de bibliotecas Angular SSR-safe e ~100% testadas sob o escopo `@rssbr/*`: **`@rssbr/state-store`** (Signals + RxJS, TTL e sync entre abas), **`@rssbr/audio`** (sintetizador Web Audio API zero-dependency), **`@rssbr/image-viewer`** (galeria, lupa no hover, lightbox e `[rssDraggable]` estilo `cdkDrag`), **`@rssbr/camera`** (câmera WebRTC inline/fullscreen com 11 molduras + overlays cadastráveis) e **`@rssbr/credit-card`** (cartão 3D interativo com flip no CVV, 8 bandeiras, validação Luhn, Signal Forms e Reactive Forms). | [Demo](https://rodrigossbr.github.io/rss-angular-libs/?lang=pt) • [@rssbr/state-store](https://www.npmjs.com/package/@rssbr/state-store) • [@rssbr/audio](https://www.npmjs.com/package/@rssbr/audio) • [@rssbr/image-viewer](https://www.npmjs.com/package/@rssbr/image-viewer) • [@rssbr/camera](https://www.npmjs.com/package/@rssbr/camera) • [@rssbr/credit-card](https://www.npmjs.com/package/@rssbr/credit-card) | `Angular 21` `TypeScript` `Signals` `Signal Forms` `Web Audio API` `WebRTC` |
| **[rss-arcade](https://github.com/rodrigossbr/rss-arcade)** | Portfólio interativo de jogos 2D retrô e tabuleiro no navegador (incluindo Damas Brasileiras com IA Minimax Alpha-Beta), explorando Canvas 60 FPS, física, Web Audio e arquitetura limpa. | [Jogar](https://rodrigossbr.github.io/rss-arcade/?lang=pt) | `Angular 22` `TypeScript` `HTML5 Canvas` `SCSS` |
| **[rss-angular-keycloak](https://github.com/rodrigossbr/rss-angular-keycloak)** | Demonstração prática de integração **Angular 21 + Keycloak 26** (Cloud Run + Docker) com OAuth2/OIDC (PKCE S256), Silent SSO, RBAC (guards + `*appHasRole`), Bearer Interceptor, inspetor de JWT e estado reativo com `@rssbr/state-store`. | [Demo](https://rodrigossbr.github.io/rss-angular-keycloak/?lang=pt) • [Repo](https://github.com/rodrigossbr/rss-angular-keycloak) | `Angular 21` `Keycloak 26` `OAuth2 / OIDC` `RBAC` `Cloud Run` |
| **[rss-angular-routes](https://github.com/rodrigossbr/rss-angular-routes)** | Guia interativo avançado de **Angular 21 Router** com standalone lazy loading, `withComponentInputBinding` + Signals, View Transitions, guards funcionais (`canActivate`, `canDeactivate`, `canMatch`), `ResolveFn`, `TitleStrategy` e Named Outlet de telemetria ao vivo. | [Demo](https://rodrigossbr.github.io/rss-angular-routes/?lang=pt) • [Repo](https://github.com/rodrigossbr/rss-angular-routes) | `Angular 21` `TypeScript` `Signals` `Angular Router` `Vitest` |
| **[rss-flutter-modular](https://github.com/rodrigossbr/rss-flutter-modular)** | Guia interativo avançado de arquitetura **Flutter Modular v7** (`createModule`, `AutoInjector 2.2` com auto-dispose, estado page-scoped `provide()` com `watch`/`select`, `RouterOutlet` aninhado, `ModularGuard` RBAC, `CustomTransition` e inspetor ao vivo). | [Demo](https://rodrigossbr.github.io/rss-flutter-modular/?lang=pt) • [Repo](https://github.com/rodrigossbr/rss-flutter-modular) | `Flutter 3.50` `Dart 3.14` `Flutter Modular 7` `Material 3` `Wasm` |
| **[rss-edu-ai-chatbot](https://github.com/rodrigossbr/rss-edu-ai-chatbot)** | **Assistente Educacional Inclusivo com IA (ED)** para estudantes com **deficiência visual e auditiva**: arquitetura híbrida (base institucional embarcada + Gemini 3.5 Flash Lite com Structured Outputs e selo de transparência de IA), recuperação adaptativa por feedback anônimo, WCAG 2.1 AAA, Web Speech (STT/TTS) e VLibras. | [Demo](https://rodrigossbr.github.io/rss-edu-ai-chatbot/?lang=pt) • [Swagger](https://rss-edu-ai-chatbot-api-488835362735.us-central1.run.app/api/docs/) | `Angular 21` `Django 5.2` `Gemini 3.5 Flash Lite` `WCAG AAA` `VLibras` `Cloud Run` |
| **[rss-tuner](https://github.com/rodrigossbr/rss-tuner)** | **Rádio Digital Neon Multiplataforma** (Desktop, Android, Android Auto, iOS, Apple CarPlay e Web) pré-configurado com **40 emissoras líderes ao vivo da Região Sul** (**RS • Grupo RBS/Guaíba/BandNews**, **SC • NSC/Jovem Pan/Alpha/Magia** e **PR • GRPCOM/CBN/89 Rock/Ouro Verde/Massa**), seletor de estados (`Sul` / `RS` / `SC` / `PR`), **6 temas Neon**, memórias `M1`–`M6` e **arquitetura 100% Zero-Backend** com validação profunda e auto-cura diária via GitHub Actions + Radio Browser API. | [Demo](https://rodrigossbr.github.io/rss-tuner/?lang=pt) • [Repo](https://github.com/rodrigossbr/rss-tuner) | `Flutter 3.50` `Dart 3.14` `Android Auto` `CarPlay` `HLS` `GitHub Actions` |

---

### ⚙️ Stack & Especialidades

- **Frontend & Arquitetura Web:** Angular (11+ anos de experiência, do AngularJS ao Angular 22), TypeScript (strict), Signals, RxJS, Flutter Web (Dart), micro-frontends e bibliotecas npm.
- **Backend & Integrações:** Java 26, Spring Boot 4, .NET / C#, Node.js, Arquitetura Hexagonal, APIs RESTful, modernização de sistemas legados, webhooks e mensageria com RabbitMQ.
- **Dados, Cloud & CI/CD:** PostgreSQL, SQL Server, Oracle, MongoDB (Atlas & GridFS), Docker, Google Cloud Run, Keycloak (IAM), Linux (Ubuntu) e esteiras no Azure DevOps & GitHub Actions.

---

### 🚴‍♂️ Fora do Terminal

Quando fecho a IDE, troco o teclado pela bicicleta — pedalando rotas de estrada e mountain bike pelo litoral do Rio Grande do Sul, acompanhado de um bom chimarrão e jogos clássicos.
