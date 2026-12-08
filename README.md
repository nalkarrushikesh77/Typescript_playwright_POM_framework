# SauceDemo Playwright & TypeScript Automation Suite

[![Playwright Tests](https://github.com/nalkarrushikesh77/Typescript_playwright_POM_framework/actions/workflows/playwright.yml/badge.svg)](https://github.com/nalkarrushikesh77/Typescript_playwright_POM_framework/actions/workflows/playwright.yml)

An end-to-end test automation framework built for the SauceDemo application using Playwright, TypeScript, and the Page Object Model (POM) design pattern, with Allure reporting and a GitHub Actions CI pipeline.

## Framework Architecture
* **Page Object Model (POM):** Decouples page locators and user actions (`pages/`) from test execution and assertions (`tests/`).
* **Type Safety:** Uses TypeScript for robust type checking and auto-completion.
* **Test Isolation:** Leverages Playwright's `test.beforeEach` hooks for independent test runs.
* **E2E Workflow:** Validates complete user checkout journey alongside isolated page-level test specs.
* **Reliable Assertions:** Waits for pages to load before asserting, using Playwright's auto-retrying (web-first) assertions to avoid flaky checks.
* **Reporting:** Allure report (steps, timings, screenshots on failure) alongside Playwright's built-in HTML report.
* **CI/CD:** GitHub Actions runs the full suite on every push and pull request to `main`, and publishes the Allure report to GitHub Pages.

## Tech Stack
| Tool | Purpose |
|---|---|
| Playwright Test | Test runner and browser automation |
| TypeScript | Test and page object code |
| Allure (`allure-playwright`, `allure-commandline`) | Test reporting |
| GitHub Actions | Continuous integration |
| GitHub Pages | Hosting the published Allure reports |

## Project Structure
```text
.
├── .github/
│   └── workflows/
│       └── playwright.yml  # CI pipeline (GitHub Actions)
├── pages/                  # Page Object Model classes
├── tests/                  # Test specification files & E2E suite
├── .gitignore              # Ignored files (node_modules, reports, .env)
├── package.json            # Project dependencies & npm scripts
└── playwright.config.ts    # Playwright runner & reporter configuration
```

## Setup & Execution

Clone repository:
```bash
git clone https://github.com/nalkarrushikesh77/Typescript_playwright_POM_framework.git
```

Install dependencies:
```bash
npm ci
```

Install Playwright browsers:
```bash
npx playwright install
```

Execute all tests (clears old results first):
```bash
npm test
```

Run a single spec file:
```bash
npm test -- tests/login.spec.ts
```

Run tests with the browser visible:
```bash
npm run test:headed
```

View Playwright HTML report:
```bash
npm run report:html
```

## Allure Reporting

Allure needs **Java 8+** installed locally (`java -version` to check).

Generate and open the Allure report after a test run:
```bash
npm run allure:generate
npm run allure:open
```

Or build a temporary report and open it in one step:
```bash
npm run allure:serve
```

The report is generated as a single self-contained `index.html` (`--single-file`), so it can also be opened by double-clicking the file.

## npm Scripts

| Script | Command | Description |
|---|---|---|
| `npm test` | `npx playwright test` | Runs all tests (runs `pretest` first) |
| `pretest` | `npm run clean` | Runs automatically before `npm test` |
| `npm run clean` | `rm -rf allure-results allure-report playwright-report test-results` | Deletes old results and reports |
| `npm run test:headed` | `npx playwright test --headed` | Runs tests with the browser visible |
| `npm run report:html` | `npx playwright show-report` | Opens Playwright's HTML report |
| `npm run allure:generate` | `npx allure generate allure-results --clean --single-file -o allure-report` | Builds the single-file Allure report |
| `npm run allure:open` | `npx allure open allure-report` | Opens the generated Allure report |
| `npm run allure:serve` | `npx allure serve allure-results` | Builds a temporary report and opens it |

## CI/CD (GitHub Actions)

The workflow in `.github/workflows/playwright.yml` runs on a GitHub-hosted `ubuntu-latest` runner.

**Triggers**
* Every push to `main`
* Every pull request into `main`
* Manually from the **Actions** tab (**Run workflow**)

**Pipeline steps**
1. Check out the code
2. Set up Node.js 20 (with npm cache) and install dependencies with `npm ci`
3. Install the Chromium browser and its system dependencies
4. Run the Playwright test suite (2 retries on CI)
5. Set up Java 17 and generate the single-file Allure report, even if tests fail
6. Upload the Allure and Playwright HTML reports as build artifacts (kept for 14 days)
7. Publish the Allure report to GitHub Pages (pushes to `main` only)
8. Print the report link in the log and on the run's Summary page

## Viewing Reports

**Online (GitHub Pages)**

Report for a specific run:
```
https://nalkarrushikesh77.github.io/Typescript_playwright_POM_framework/allure-reports/<run-number>/index.html
```


The run number is shown in the **Actions** tab next to each run (for example, "Playwright Tests #2").

**Download (build artifacts)**

Open a run in the **Actions** tab, scroll to **Artifacts**, and download `reports-run-<run-number>`. Unzip it and open `allure-report/index.html`.