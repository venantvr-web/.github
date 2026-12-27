# venantvr.web

Projets web open source, extensions VS Code, qualité CSS, Lighthouse AI et capture web.

## Repos

### Qualité web, SEO et capture

[![NodeJS.CSS.Extractor](./badges/NodeJS.CSS.Extractor.svg)](https://github.com/venantvr-web/NodeJS.CSS.Extractor) <sup>public</sup>
*Node / Express* — Extracteur de CSS critique : Puppeteer pour le rendering headless, clean-css pour la minification, API REST Express, tests Jest + Supertest.

[![NodeJS.CSS.Refactoring](./badges/NodeJS.CSS.Refactoring.svg)](https://github.com/venantvr-web/NodeJS.CSS.Refactoring) <sup>public</sup>
*TypeScript / Playwright* — Plateforme d'intelligence CSS : audit multi-pages avec scoring de confiance, détection de régressions visuelles, CLI `css-audit`, Playwright pour le crawl, Vitest pour les tests.

[![vuejs.lighthouse.llm](./badges/vuejs.lighthouse.llm.svg)](https://github.com/venantvr-web/vuejs.lighthouse.llm) <sup>public</sup>
*Vue 3 / Vite* — Lighthouse AI Analyzer local-first : audit de performance Lighthouse, analyse par LLM, suivi quotidien (Watchlist, Briefing) et optimisation GEO / `llms.txt`.

[![Rust.Tor.Snapshotter](./badges/Rust.Tor.Snapshotter.svg)](https://github.com/venantvr-web/Rust.Tor.Snapshotter) <sup>public</sup>
*Rust / Axum / SQLx* — Snapshotter périodique de pages web routé via Tor (SOCKS5) : binaire unique, stockage SQLite, dashboard web et miroir optionnel sur Google Drive.

### Outillage développeur et modélisation

[![typescript-vscode-interface](./badges/typescript-vscode-interface.svg)](https://github.com/venantvr-web/typescript-vscode-interface) <sup>public</sup>
*TypeScript / VS Code API* — Extension VS Code de pilotage par WebSocket : déclenchement de tests, gestion de fichiers, listing de projets, port et tâches configurables.

[![typescript-vscode-paster](./badges/typescript-vscode-paster.svg)](https://github.com/venantvr-web/typescript-vscode-paster) <sup>public</sup>
*TypeScript / VS Code API* — Extension VS Code de collage intelligent : parse de snippets multi-fichiers générés par un LLM avec prévisualisation et diff.

## Stack

[![Stack](https://skillicons.dev/icons?i=vue,ts,js,rust,docker,git&theme=dark)](https://skillicons.dev)

- **Vue.js 3 / Vite** pour les dashboards web local-first
- **TypeScript / VS Code API** pour les extensions développeur et l'audit CSS
- **Node.js / Express** pour les backends et outils CLI
- **Rust / Axum / SQLx** pour la capture web via Tor
- **Playwright / Puppeteer** pour le crawl, l'extraction et l'audit CSS
