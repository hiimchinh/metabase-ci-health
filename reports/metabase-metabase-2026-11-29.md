# CI health: metabase/metabase, 2026-11-23 to 2026-11-29

49383 completed runs · 307 commits flipped from fail to pass with no code change.
Generated 2026-11-30T11:25:40.068Z from the public GitHub Actions API. Failed jobs read for 300 of the 307 flips.

## Look here first

1. **Run tests**: 299 commits failed and then passed with no code change.
2. **app-db-tests / Postgres Latest EE App DB Tests (Part 3)**: failed in 34 of those flips, the most of any job. Open its last failed log first.
3. **Run tests**: slowest at p95, 42.4 min from first job start to last job end. Pull requests wait on it.
4. **Cross-branch migration tests**: longest wait for a runner at p95, 1.3 min before the first job starts.

## Flaky jobs

Jobs that failed in an attempt whose commit later passed in the same workflow.

| Job | Flips | Workflow |
|---|---:|---|
| app-db-tests / Postgres Latest EE App DB Tests (Part 3) | 34 | Run tests |
| app-db-tests / MySQL 9 EE App DB Tests (Part 3) | 33 | Run tests |
| driver-tests / SQL Server 2022 Driver Tests | 29 | Run tests |
| app-db-tests / MariaDB Latest EE App DB Tests (Part 3) | 24 | Run tests |
| driver-tests / MotherDuck Driver Tests 0 | 23 | Run tests |
| driver-tests / MotherDuck Driver Tests 1 | 19 | Run tests |
| driver-tests / Redshift Transforms Python Tests | 19 | Run tests |
| sdk-tests / SDK e2e tests for compatibility with (host/sample) apps / e2e-host-app-vite-6-data-app-host-app-e2e-tests-development-bundle | 19 | Run tests |
| e2e-tests / e2e-group-15-ee / e2e-tests-e2e-group-15-ee | 17 | Run tests |
| sdk-tests / SDK e2e tests for compatibility with (host/sample) apps / e2e-host-app-vite-6-data-app-host-app-e2e-tests-production-bundle | 17 | Run tests |
| backend-tests / Java 25 OSS App DB Tests (Part 2) | 12 | Run tests |
| loki-tests / loki-run | 12 | Run tests |
| loki-tests / visual-test | 12 | Run tests |
| app-db-tests / MariaDB Latest EE App DB Tests (Part 2) | 11 | Run tests |
| app-db-tests / MySQL 9 EE App DB Tests (Part 2) | 11 | Run tests |
| driver-tests / Postgres 14.x Driver Tests Part 1 | 11 | Run tests |
| app-db-tests / MySQL 8 EE App DB Tests (Part 3) | 10 | Run tests |
| app-db-tests / Postgres 14.x EE App DB Tests (Part 3) | 10 | Run tests |
| backend-tests / Java 25 EE App DB Tests (Part 2) | 10 | Run tests |
| driver-tests / Redshift EE (Excluding Upload Tests) Part 2 | 10 | Run tests |
| app-db-tests / Postgres Latest EE App DB Tests (Part 2) | 9 | Run tests |
| frontend-tests / fe-tests-unit (1) | 9 | Run tests |
| e2e-tests / oss-subset-oss / e2e-tests-oss-subset-oss | 7 | Run tests |
| app-db-tests / MariaDB 10.6 EE App DB Tests (Part 3) | 6 | Run tests |
| driver-tests / Postgres Latest Transforms Python Tests | 6 | Run tests |

## Workflows

Flips and failure rate cover every run in the window. Timings come from job timestamps of the latest runs (sample size in the last column).

| Workflow | Runs | Fail | Flips | p50 min | p95 min | p95 queue min | Sample |
|---|---:|---:|---:|---:|---:|---:|---:|
| Run tests | 2466 | 42% | 299 | 34 | 42.4 | 0.1 | 20 |
| Lint | 2470 | 0% | 3 | 9.5 | 10.5 | 0.2 | 20 |
| Cross-branch migration tests | 245 | 6% | 2 | 12.3 | 12.9 | 1.3 | 20 |
| Check migration versions | 3194 | 0% | 1 | 0.4 | 1.1 | 0.1 | 20 |
| Chromatic Storybook deployment | 2681 | 0% | 1 | 0.4 | 0.5 | 0.1 | 20 |
| Mage Tests | 136 | 0% | 1 | 4.1 | 4.7 | 0.1 | 20 |
| CLJS | 2460 | 1% | 0 | 0.4 | 3.2 | 0.1 | 20 |
| Serialization | 2397 | 0% | 0 | 0.4 | 0.5 | 0.1 | 20 |
| Check doc links | 2254 | 0% | 0 | 0.9 | 1.3 | 0.1 | 20 |
| PR Checks | 2251 | 2% | 0 | 0.2 | 0.2 | 0.1 | 20 |
| Random metareview | 252 | 0% | 0 | 0.1 | 0.2 | 0.4 | 20 |
| Docs images to CDN | 18 | 11% | 0 | 0.2 | 0.8 | 0 | 14 |
| Check pre-resolved aliases | 14 | 0% | 0 | 0.3 | 0.4 | 0.1 | 10 |
| Build scripts | 14 | 0% | 0 | 0.9 | 2.3 | 0.1 | 10 |
| API Contracts | 11 | 18% | 0 | 5.8 | 6.6 | 0.1 | 11 |
