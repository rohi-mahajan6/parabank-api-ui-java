# parabank-api-ui-java

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg">
  <img src="docs/readme/banner-light.svg" alt="parabank-api-ui-java. Hybrid UI and REST API tests that check money movements match in both" width="100%">
</picture>

Hybrid UI and REST API test framework for a demo banking app, checking that money movements stay consistent between the API and the UI.

[![E2E](https://github.com/rohi-mahajan6/parabank-api-ui-java/actions/workflows/e2e.yml/badge.svg)](https://github.com/rohi-mahajan6/parabank-api-ui-java/actions/workflows/e2e.yml)
[![Top language](https://img.shields.io/github/languages/top/rohi-mahajan6/parabank-api-ui-java)](https://github.com/rohi-mahajan6/parabank-api-ui-java)
[![Selenium](https://img.shields.io/badge/Selenium-4-43B02A?logo=selenium&logoColor=white)](https://www.selenium.dev)
[![REST Assured](https://img.shields.io/badge/REST%20Assured-API%20tests-5C8A3A)](https://rest-assured.io)
[![TestNG](https://img.shields.io/badge/TestNG-red)](https://testng.org)
[![Allure](https://img.shields.io/badge/Allure-report-orange)](https://rohi-mahajan6.github.io/parabank-api-ui-java/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com)
[![License: MIT](https://img.shields.io/github/license/rohi-mahajan6/parabank-api-ui-java)](LICENSE)

![Allure report overview on GitHub Pages](docs/readme/allure-overview.png)

The [Allure report](https://rohi-mahajan6.github.io/parabank-api-ui-java/) on GitHub Pages, published by the scheduled run on 2026-12-19: 26 read-only tests on the public site, 40 passed and 6 known defects on the Docker copy. Times are shown in the viewer's time zone.

> ⚠️ The target app is **ParaBank**, a public demo banking site by Parasoft used for practice. This project is not affiliated with Parasoft. The public site is only read. Anything that creates or moves data runs against a throwaway Docker copy in CI.

## Contents

- [1. Problem statement](#1-problem-statement)
- [2. Application under test](#2-application-under-test)
- [3. Scope](#3-scope)
- [4. Architecture](#4-architecture)
- [5. Tech stack](#5-tech-stack)
- [6. Execution evidence](#6-execution-evidence)
- [7. Known defects / findings](#7-known-defects--findings)
- [Quick start](#quick-start)
- [8. Run locally](#8-run-locally)
- [9. CI/CD](#9-cicd)
- [10. Responsible use](#10-responsible-use)
- [11. Next steps](#11-next-steps)

## 1. Problem statement

Verify that money movements (transfer, bill pay, loan, opening an account) are correct to the cent, and that the UI and the REST API agree about balances and transactions. Do it without touching shared public data.

## 2. Application under test

| Item         | Value                                                                                                        |
| ------------ | ------------------------------------------------------------------------------------------------------------ |
| App          | [ParaBank](https://parabank.parasoft.com) by Parasoft                                                        |
| Type         | Web UI + REST API (`/parabank/services/bank`, OpenAPI 3.0.1)                                                 |
| Credentials  | Public demo credentials, read from `.env` locally and from repository secrets in CI. Never hard-coded.       |
| Environments | `public`: parabank.parasoft.com, read-only smoke. `docker`: `parasoft/parabank` container in CI, full suite. |

![ParaBank Accounts Overview signed in as the public demo user](docs/readme/app-overview.png)

![ParaBank Transfer Funds form](docs/readme/app-transfer.png)

The public site on 2026-12-19, signed in with the published demo account: Accounts Overview, and the Transfer Funds form (opened only, nothing submitted).

## 3. Scope

**Read-only suite** (`testng-smoke.xml`, safe on the public site):

| Area         | Tests                                                                                                                     |
| ------------ | ------------------------------------------------------------------------------------------------------------------------- |
| Login API    | valid login (200 + schema), wrong password (400), unknown user (400)                                                      |
| Accounts API | account list (schema, owner, non-empty), single account matches list, missing account (400), non-numeric id (404), XML by default |
| Transactions | list (schema, owner), filter by amount, date range, month + type                                                          |
| Contract     | JSON schemas for Customer, Account, Account[], Transaction[]                                                              |
| UI           | valid login, empty credentials, logout, accounts overview structure, activity Debit filter                                |
| DockerGuard  | 5 unit tests: writes blocked on public, public host blocked even in Docker mode, unknown target blocked                   |

**Docker-only suite** (`testng-regression.xml`, adds the groups `write`, `docker` and `known-defect`). Runs in CI only; results in section 6.

| Area         | Tests                                                                                                                                  |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| Open account | API: opening deposit moves exactly; hybrid: open SAVINGS in the UI, API shows type and owner                                          |
| Transfer     | API: exact move (source −X, destination +X); invalid amounts (0, 0.00, −5.00, abc), same account, non-existent account, overdraft; hybrid: UI transfer, API balances and debit/credit pair |
| Bill pay     | UI: empty submit validation, account mismatch; hybrid: UI payment, API balance and debit                                               |
| Loan         | API: approved within limits (LOAN account, down payment debited), denied for down payment above balance, denied far above limits; hybrid: UI loan approved |
| Login        | wrong password rejected (confirms or rejects finding Q1)                                                                               |

## 4. Architecture

```
├── src/main/java/io/github/rohimahajan6/parabank/
│   ├── config/        # Config (system property > env var > .env), TestEnv (public | docker)
│   ├── guard/         # DockerGuard, WriteBlockedException
│   ├── api/           # ApiClient (RestAssured, JSON by default, Allure request/response attachments)
│   │   └── model/     # Customer, Account, Transaction, Payee, LoanResponse (BigDecimal for money)
│   └── ui/
│       ├── driver/    # DriverFactory (Chrome via Selenium Manager)
│       └── pages/     # LoginPage, OverviewPage, ActivityPage, OpenAccountPage,
│                      # TransferPage, BillPayPage, RequestLoanPage
├── src/test/java/io/github/rohimahajan6/parabank/
│   ├── tests/api/     # API tests
│   ├── tests/ui/      # UI tests
│   ├── tests/hybrid/  # act in the UI, verify through the API
│   ├── tests/contract/# JSON schema checks
│   ├── tests/unit/    # DockerGuard unit tests
│   └── support/       # BaseUiTest, LiveData, Money, DockerResetListener
├── src/test/resources/schemas/
├── testng-smoke.xml       # read-only, public-safe
├── testng-regression.xml  # full suite, Docker only
├── docker-compose.yml
└── .github/workflows/e2e.yml
```

```mermaid
flowchart LR
    T[tests: api, ui, hybrid, contract] --> A[ApiClient<br/>REST Assured]
    T --> P[page objects<br/>Selenium]
    A -- "write calls" --> G{DockerGuard}
    P -- "write actions" --> G
    G -- "TEST_ENV=docker,<br/>not the public host" --> D[(parasoft/parabank<br/>Docker, CI)]
    G -- "otherwise" --> X[WriteBlockedException]
    A -- "reads" --> PUB[(parabank.parasoft.com<br/>read-only)]
    P -- "reads" --> PUB
```

- **DockerGuard.** Every API method and page-object action that creates or changes data calls the guard first. It throws unless `TEST_ENV=docker` **and** the target is not the public ParaBank host. Writing to the public site is blocked in code, not just by convention.
- **Two suites.** `testng-smoke.xml` runs only read-only tests. `testng-regression.xml` runs everything and is used only with Docker.
- **Known starting data.** `DockerResetListener` calls `POST /initializeDB` once before the Docker suite (through the guard).
- **Data found at run time.** The public data is shared and changes constantly, so tests pick accounts through read-only API calls and skip with a reason if the data they need is not there. Write tests measure balances before and after instead of assuming starting values.
- **Money as BigDecimal.** Balances and amounts are compared with `BigDecimal`, never `double`.

## 5. Tech stack

Java 17, Maven, Selenium 4 (Selenium Manager), REST Assured, TestNG, AssertJ, Jackson, REST Assured JSON Schema Validator, Allure, dotenv-java, SLF4J, Docker (CI service container), GitHub Actions, GitHub Pages.

> [!NOTE]
> Surefire is kept on 3.5.x: 3.6+ runs TestNG on the JUnit Platform and no longer reads TestNG suite XML files.

## 6. Execution evidence

**Local run, 2026-11-24 15:38 IST** (Windows 11, Java 17.0.21, Maven 3.10.2, public site, read-only suite, one thread, headless Chrome):

```
mvn -B -ntp test -DsuiteXml=testng-smoke.xml -DHEADLESS=true
Tests run: 26, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

All 39 API requests recorded in the Allure attachments for that run were `GET`. An earlier run the same day had 27 tests (26 passed, 1 skipped): the skipped one was the wrong-password UI test, which has since moved to the Docker-only group.

**CI run [45376749272](https://github.com/rohi-mahajan6/parabank-api-ui-java/actions/runs/45376749272), 2026-11-24** (before the known-defect marking):

| Job                        | Result                                                                                       |
| -------------------------- | -------------------------------------------------------------------------------------------- |
| Smoke (public site)        | 26 tests, 26 passed                                                                          |
| Full suite (Docker)        | 45 tests, 39 passed, 6 failed. The 6 failures are the ParaBank defects PB-001 to PB-006 below. |

| Evidence              | Link                                                                                            |
| --------------------- | ----------------------------------------------------------------------------------------------- |
| CI runs               | [Actions](https://github.com/rohi-mahajan6/parabank-api-ui-java/actions/workflows/e2e.yml)    |
| Live Allure report    | [rohi-mahajan6.github.io/parabank-api-ui-java](https://rohi-mahajan6.github.io/parabank-api-ui-java/) |
| Scheduled runs (cron) | `30 0 * * *` UTC = 06:00 IST                                                                    |

![GitHub Actions page of a scheduled E2E run](docs/readme/ci-run.png)

The public page of [run 50449695746](https://github.com/rohi-mahajan6/parabank-api-ui-java/actions/runs/50449695746), the scheduled run on 2026-12-19: smoke, full Docker suite, Allure report and Pages deploy green.

## 7. Known defects / findings

### ParaBank defects (confirmed on Docker)

Found by the Docker suite in CI run [45376749272](https://github.com/rohi-mahajan6/parabank-api-ui-java/actions/runs/45376749272) on 2026-11-24, against `parasoft/parabank` (digest `sha256:13fc1052…`) after `POST /initializeDB`. Numbers are copied from the evidence attachments in that run.

Each test asserts the **correct** behaviour and belongs to the `known-defect` group. While the defect reproduces, the test is reported as skipped with a `KNOWN DEFECT PB-xxx` message and its evidence, and appears under **Known defects** in the Allure Categories tab, so the build stays green without hiding it. If a defect stops reproducing, the test fails so this table gets updated.

| ID     | Severity | Request                                                                 | Expected                                         | Actual (evidence)                                                                                                                                          |
| ------ | -------- | ----------------------------------------------------------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PB-001 | Low      | `POST /transfer?fromAccountId=54321&toAccountId=13344&amount=0`         | 4xx, no money moved                              | 200 "Successfully transferred $0 from account #54321 to account #13344". Balances unchanged (54321: 1351.12 → 1351.12; 13344: 1231.10 → 1231.10).            |
| PB-002 | Low      | same, `amount=0.00`                                                      | 4xx, no money moved                              | 200 "Successfully transferred $0.00 …". Balances unchanged (54321: 1351.12 → 1351.12; 13344: 1231.10 → 1231.10).                                            |
| PB-003 | High     | same, `amount=-5.00`                                                     | 4xx, no money moved                              | 200 "Successfully transferred $-5.00 …". **Money moved backwards:** source 54321 1351.12 → 1356.12 (+5.00), destination 13344 1231.10 → 1226.10 (−5.00).       |
| PB-004 | High     | same, `amount=2356.12` (source balance 1356.12 + 1000.00)               | 4xx, no money moved                              | 200 "Successfully transferred $2356.12 …". **Source overdrawn:** 54321 1356.12 → −1000.00; destination 13344 1226.10 → 3582.22.                              |
| PB-005 | Low      | `POST /transfer?fromAccountId=13344&toAccountId=13344&amount=1.00`      | 4xx, no transactions recorded                    | 200 "Successfully transferred $1.00 from account #13344 to account #13344". Balance unchanged (3569.88 → 3569.88). Whether a debit/credit pair is recorded: _pending, measured from the next CI run_. |
| PB-006 | Medium   | `POST /createAccount?customerId=12212&newAccountType=1&fromAccountId=13344` | Response shows the new account's real balance | 200 `{"id":13677,"customerId":12212,"type":"SAVINGS","balance":0}`, but `GET /accounts/13677` shows 100.00 and source 13344 dropped 3469.88 → 3369.88 (100.00). The deposit works; the response reports it wrongly. |

For contrast, the same run correctly rejected a non-numeric amount (`abc`) and a transfer to a non-existent account, with no money moved.

### Observations from exploring the public site

Details in [docs/exploration-notes.md](docs/exploration-notes.md).

| ID | Area             | Observation                                                                                                                                                  | Status                       |
| -- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------- |
| Q1 | Login (UI)       | A wrong password, and an unknown username, logged in as John Smith (2 of 2 attempts in fresh sessions). The API rejects the same credentials with 400.       | Not reproduced on Docker; public site only (CI run 45375606515, `wrongPasswordIsRejected` passed) |
| Q6 | Transactions API | Date filters only accept `MM-dd-yyyy`. An ISO date (`2026-11-24`) returns 200 with an empty list instead of a validation error.                             | Observed on public site      |
| Q7 | Transactions API | `GET /accounts/{id}/transactions` returns 400 "Could not find transactions for account #{id}" when there are none; the date filters return 200 `[]` instead. | Observed on public site      |

## Quick start

The smoke suite from [Run locally](#8-run-locally), with the output I got on a local run on 2026-12-19 (`.env` filled in with the published demo account).

```bash
mvn test
```

Ends with `Tests run: 26, Failures: 0, Errors: 0, Skipped: 0` and `BUILD SUCCESS`; the suite took about 80 seconds here.

## 8. Run locally

Requires Java 17 and Maven. Locally, only the public read-only smoke suite runs.

```bash
git clone https://github.com/rohi-mahajan6/parabank-api-ui-java.git
cd parabank-api-ui-java
cp .env.example .env          # then set PARABANK_USERNAME and PARABANK_PASSWORD
mvn test                      # smoke suite (default)
mvn allure:serve              # open the Allure report
```

## 9. CI/CD

`.github/workflows/e2e.yml` runs on push to `main`, on pull requests, nightly at 06:00 IST, and on demand.

- **Smoke (public site):** read-only suite against parabank.parasoft.com, `TEST_ENV=public`.
- **Full suite (Docker):** ParaBank runs as a `services:` container pinned by image digest. The job waits up to 180 s for it to start, then runs the regression suite with `TEST_ENV=docker`.
- **Allure report:** results from both jobs are tagged with their environment (so the read-only tests that run in both jobs are not merged as retries), combined into one report, uploaded as an artifact, and deployed to GitHub Pages from `main` only.

Setup on GitHub: add `PARABANK_USERNAME` and `PARABANK_PASSWORD` repository secrets, and set Pages to deploy from GitHub Actions.

## 10. Responsible use

- Public site: read-only, one thread, one scheduled run per day. No account creation, transfers, bill payments, loans, registrations or profile updates.
- Everything that writes data runs against a throwaway container.
- Only obviously fake data is entered.
- ParaBank's login API takes the password in the URL path (`GET /login/{username}/{password}`), so the public demo password appears in console logs and in the Allure request attachments. This is a known limitation of the demo API, not a secret leak: the credentials are ParaBank's published demo account.

## 11. Next steps

_Pending: after the first CI run._
