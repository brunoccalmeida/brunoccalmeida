### Hi, I'm Bruno 👋

QA Automation Engineer (SDET) in São Paulo, Brazil. I build test automation from scratch: suites, CI pipelines and the tooling around them, with AI agents doing the typing and CI deciding what ships.

**At work** (a large, highly regulated enterprise): main author of my team's core UAT regression suites (Python/Behave and Java/Cucumber), running unattended on Jenkins and Kubernetes, plus the AI agent tooling the team uses around them.

**Portfolio** (each one has a live report, CI gates and documented bugs found in the app under test; current counts are in each README):

| Project | Stack | Highlights |
| --- | --- | --- |
| [playwright-nextjs-e2e-ci](https://github.com/brunoccalmeida/playwright-nextjs-e2e-ci) | Playwright, TypeScript, Next.js, Postgres | E2E, accessibility (axe, WCAG 2.2 AA) and API contract tests against a production build; known issues in the app documented and pinned by tests that flag when they get fixed; the same suite passes on GitHub Actions and GitLab CI |
| [doc-intake-pipeline](https://github.com/brunoccalmeida/doc-intake-pipeline) | Python, Claude/OpenAI, pydantic | LLM receipt extraction with source citations; per-field evals gate CI, and on the public eval set no auto-accepted value is wrong (doubtful ones go to a person) |
| [playwright-qa-starter-kit](https://github.com/brunoccalmeida/playwright-qa-starter-kit) | Playwright, TypeScript, zod | API and E2E tests on Chromium and Firefox; 6 real defects found, each pinned by a test; nightly runs, a guide to adapt it to a new app |
| [uat-automation-framework](https://github.com/brunoccalmeida/uat-automation-framework) | Python, Behave, Selenium, Allure | 900+ tests built with double-loop TDD (BDD scenarios driving unit and integration tests), cross-browser in docker-selenium, security gates |

**Stack:** Python · TypeScript · Java · Playwright · Selenium · pytest · Behave/Cucumber · LLM evals · GitHub Actions · GitLab CI · Jenkins · Docker · Kubernetes

🇧🇷 Portuguese · 🇺🇸 English · 🇪🇸 Spanish
