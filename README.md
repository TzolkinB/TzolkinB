# Hi, I'm Kimberly 👋

I build test automation with Playwright and Cypress, and tools that check whether those tests catch real bugs.

## 🔍 Featured: [QA Skills for Claude Code](https://github.com/TzolkinB/skills)

[![validate](https://github.com/TzolkinB/skills/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/TzolkinB/skills/actions/workflows/validate.yml)

**Know which passing tests protect you.** AI can write tests that pass without checking anything real. These skills help you find them.

| When you're asking… | Run |
|---|---|
| Would this passing test notice a bug? | [`/audit-test`](https://github.com/TzolkinB/skills/blob/main/skills/audit-test/SKILL.md) breaks the code on purpose, then runs the test |
| What did my tests miss? | [`/coverage-review`](https://github.com/TzolkinB/skills/blob/main/skills/coverage-review/SKILL.md) finds missing cases and weak assertions |
| Is this PR ready to ship? | [`/gate`](https://github.com/TzolkinB/skills/blob/main/skills/gate/SKILL.md) turns the test evidence into an advisory `ship`, `canary` or `hold` |

```
/plugin marketplace add TzolkinB/skills
/plugin install kimbell-skills@kimbell
```

## 🧪 Test suites

| Project | What it is | CI |
|---|---|---|
| [playwright-test-collection](https://github.com/TzolkinB/playwright-test-collection) | Playwright workspace | [![CI](https://github.com/TzolkinB/playwright-test-collection/actions/workflows/playwright.yml/badge.svg?branch=master)](https://github.com/TzolkinB/playwright-test-collection/actions/workflows/playwright.yml) |
| [loop-playwright](https://github.com/TzolkinB/loop-playwright) | Data-driven Playwright suite | [![CI](https://github.com/TzolkinB/loop-playwright/actions/workflows/playwright.yml/badge.svg?branch=master)](https://github.com/TzolkinB/loop-playwright/actions/workflows/playwright.yml) |
| [cypress-test-collection](https://github.com/TzolkinB/cypress-test-collection) | Checkers UI + Deck of Cards API | [![CI](https://github.com/TzolkinB/cypress-test-collection/actions/workflows/cicd.yml/badge.svg?branch=main)](https://github.com/TzolkinB/cypress-test-collection/actions/workflows/cicd.yml) |
| [Memory](https://github.com/TzolkinB/Memory) | Two-player memory card game | [![CI](https://github.com/TzolkinB/Memory/actions/workflows/cicd.yml/badge.svg?branch=master)](https://github.com/TzolkinB/Memory/actions/workflows/cicd.yml) |
| [portfolio-react](https://github.com/TzolkinB/portfolio-react) | React portfolio with Cypress tests | [![CI](https://github.com/TzolkinB/portfolio-react/actions/workflows/cicd.yml/badge.svg?branch=master)](https://github.com/TzolkinB/portfolio-react/actions/workflows/cicd.yml) |
