# CI health: metabase/metabase, 2026-11-16 to 2026-11-22

49283 completed runs · 362 commits flipped from fail to pass with no code change.
Generated 2026-11-23T10:38:54.185Z from the public GitHub Actions API. Failed jobs read for 300 of the 362 flips.

## Look here first

1. **Run tests**: 332 commits failed and then passed with no code change.
2. **driver-tests / SQL Server 2022 Driver Tests**: failed in 42 of those flips, the most of any job. Open its last failed log first.
3. **Run tests**: slowest at p95, 39.5 min from first job start to last job end. Pull requests wait on it.
4. **Cross-branch migration tests**: longest wait for a runner at p95, 0.3 min before the first job starts.

## Flaky jobs

Jobs that failed in an attempt whose commit later passed in the same workflow.

| Job | Flips | Workflow |
|---|---:|---|
| driver-tests / SQL Server 2022 Driver Tests | 42 | Run tests |
| app-db-tests / Postgres Latest EE App DB Tests (Part 3) | 19 | Run tests |
| backend-tests / Java 25 EE App DB Tests (Part 2) | 17 | Run tests |
| e2e-tests / e2e-group-03-ee / e2e-tests-e2e-group-03-ee | 17 | Run tests |
| app-db-tests / Postgres Latest EE App DB Tests (Part 2) | 15 | Run tests |
| backend-tests / Java 25 OSS App DB Tests (Part 2) | 14 | Run tests |
| backend-tests / Java 25 OSS App DB Tests (Part 1) | 12 | Run tests |
| app-db-tests / MariaDB Latest EE App DB Tests (Part 2) | 11 | Run tests |
| app-db-tests / Postgres 14.x Enterprise Tests | 11 | Run tests |
| driver-tests / Redshift OSS (Excluding Upload Tests) Part 1 | 11 | Run tests |
| driver-tests / Redshift Transforms Python Tests | 11 | Run tests |
| frontend-tests / fe-tests-unit (1) | 10 | Run tests |
| app-db-tests / Postgres Latest Enterprise Tests | 9 | Run tests |
| app-db-tests / MariaDB Latest EE App DB Tests (Part 3) | 8 | Run tests |
| app-db-tests / MySQL 9 EE App DB Tests (Part 2) | 8 | Run tests |
| app-db-tests / Postgres 14.x EE App DB Tests (Part 3) | 8 | Run tests |
| backend-tests / Java 25 Enterprise Tests | 8 | Run tests |
| driver-tests / Spark SQL | 8 | Run tests |
| e2e-tests / e2e-group-05-ee / e2e-tests-e2e-group-05-ee | 8 | Run tests |
| app-db-tests / MariaDB Latest Enterprise Tests | 7 | Run tests |
| app-db-tests / MySQL 9 Enterprise Tests | 7 | Run tests |
| backend-tests / Java 25 EE App DB Tests (Part 1) | 7 | Run tests |
| driver-tests / Postgres Latest Driver Tests Part 1 | 7 | Run tests |
| e2e-tests / e2e-group-10-ee / e2e-tests-e2e-group-10-ee | 7 | Run tests |
| e2e-tests / e2e-group-13-ee / e2e-tests-e2e-group-13-ee | 7 | Run tests |

## Workflows

Flips and failure rate cover every run in the window. Timings come from job timestamps of the latest runs (sample size in the last column).

| Workflow | Runs | Fail | Flips | p50 min | p95 min | p95 queue min | Sample |
|---|---:|---:|---:|---:|---:|---:|---:|
| Run tests | 2429 | 42% | 332 | 34.4 | 39.5 | 0.2 | 20 |
| Lint | 2422 | 2% | 8 | 9.3 | 10.1 | 0.1 | 20 |
| Check doc links | 2121 | 0% | 5 | 1.1 | 1.4 | 0.1 | 20 |
| Check migration versions | 3170 | 0% | 4 | 0.4 | 0.5 | 0.1 | 20 |
| Chromatic Storybook deployment | 2627 | 0% | 3 | 0.4 | 0.5 | 0.1 | 20 |
| CLJS | 2419 | 2% | 3 | 2.7 | 3.5 | 0.1 | 20 |
| PR Checks | 2122 | 3% | 3 | 0.1 | 0.2 | 0.1 | 20 |
| Serialization | 2309 | 0% | 2 | 0.4 | 0.6 | 0.1 | 20 |
| Update Loki Snapshots | 778 | 1% | 1 | 12.6 | 14.4 | 0.1 | 7 |
| Cross-branch migration tests | 261 | 16% | 1 | 11.4 | 13.1 | 0.3 | 20 |
| Mage Tests | 204 | 0% | 0 | 4.5 | 4.8 | 0.1 | 20 |
| Check pre-resolved aliases | 40 | 0% | 0 | 0.3 | 0.5 | 0.2 | 20 |
| Build scripts | 39 | 0% | 0 | 0.9 | 2.2 | 0.1 | 20 |
| Cleanup caches by a branch | 14 | 0% | 0 | 0.2 | 0.3 | 0.1 | 14 |
