<!-- markdownlint-disable MD024 -->
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

* [PR-363](https://github.com/itk-dev/economics/pull/363)
  * Composer upgrades.
  * Raised the minimum PHP version to 8.4.
* [PR-362](https://github.com/itk-dev/economics/pull/362)
  * Fixed a project billing failure on issues with long names. The invoice entry product is now cut
  to 255 characters.
* [PR-359](https://github.com/itk-dev/economics/pull/359)
  * Checked RabbitMQ health on the server with `nc` every 10s instead of `rabbitmq-diagnostics` every second.
* [PR-358](https://github.com/itk-dev/economics/pull/358)
  * Fixed the stray comma between the hidden-row chips in the planning, workload and
    invoicing-rate views.
  * Removed two dead `data-storage-key` attributes, a self-nested condition and a typo in the
    cybersecurity notice label, and recorded the worklog anonymisation scope in `docs/adr`.

## [3.9.0] - 2026-09-07

* [PR-357](https://github.com/itk-dev/economics/pull/357)
  * Added a contact list to service agreements holding name, email and freely created role tags,
    shown as a count and a dialog in the overview; the old contact columns are kept, deprecated.
  * Laid the contacts out as a card grid, gave both modals one shell and roles chips, offered
    "tilføj som ny rolle" while typing, and made role names reuse case-insensitively.
* [PR-344](https://github.com/itk-dev/economics/pull/344)
  * Added architecture decision records in `docs/adr`, recording nine decisions already live in the code.
  * Trimmed this changelog to one- and two-line entries, moving the design reasoning it had accumulated
    into the records that own each topic.
  * Restored the `include` filter on the project ids that scope the sync, which a second `->where()` was
    discarding — issues, milestones and worklogs were synced for every known project.
* [PR-356](https://github.com/itk-dev/economics/pull/356)
  * Added Release to system owner notices.
* [PR-352](https://github.com/itk-dev/economics/pull/352)
  * Made project, client and project lead searchable dropdowns on the service agreement form,
    sorted by the name shown rather than by database order.
* [PR-350](https://github.com/itk-dev/economics/pull/350)
  * Added a CSV export of the filtered worklog list, streamed in keyset-paged chunks so every page
    is included at constant memory.
* [PR-351](https://github.com/itk-dev/economics/pull/351)
  * Pinned the selectable-hours total to its own project, covering the unbilled-as-NULL worklog
    that no fixture row has.
* [PR-350](https://github.com/itk-dev/economics/pull/350)
  * Fixed the worklog picker's total hours covering a day more than the list below it, because
    the period filter shifted itself each time the query was built.
* [PR-331](https://github.com/itk-dev/economics/pull/331)
  * Added entity, form, command and controller flow tests: coverage 64% to 90%, the gate 62 to 85.
  * Documented the two test isolation regimes and the `use_savepoints` dependency in `CLAUDE.md`.
* [PR-349](https://github.com/itk-dev/economics/pull/349)
  * Added a worklog page under Admin for searching and filtering every worklog in Economics.
* [PR-348](https://github.com/itk-dev/economics/pull/348)
  * Removed the `app:migrate-from-jira-economics` command and its migration doc — the JiraEconomics
    cutover is done and the doc referenced five commands that no longer exist.
* [PR-333](https://github.com/itk-dev/economics/pull/333)
  * Documented the Leantime sync in `docs/leantime-sync.md`: the scheduled jobs, the command options, and the
    paging, incrementality and deletion behaviour that is not obvious from the code.
  * Rewrote `README.md`'s `Synchronization` section, which named a `QueueSyncCommand`, an `app:queue-sync` and
    a `DataProviderServiceInterface` that do not exist, and credited the Symfony Scheduler for work cron does.
* [PR-346](https://github.com/itk-dev/economics/pull/346)
  * Clicking a cell in the workload report now opens the worklogs behind the number, marking any
    that were deleted in the source but still counted.
* [PR-298](https://github.com/itk-dev/economics/pull/298)
  * Save hidden rows per report instead of sharing one list across planning and reports.
  * Added hidden projects to planning projects view.
* [PR-297](https://github.com/itk-dev/economics/pull/297)
  * Added group filter to workload report and invoicing rate report.
* [PR-329](https://github.com/itk-dev/economics/pull/329)
  * Blocked worklog selection on recorded invoices.
* [PR-328](https://github.com/itk-dev/economics/pull/328)
  * Added selected and total hours to the worklog selection list.
* [PR-279](https://github.com/itk-dev/economics/pull/279)
  * Anonymize worklogs after 5 years.
  * `app:anonymize-worklogs` now reports how many worklogs it anonymized, and the fixtures
    include a few worklogs old enough for it to act on.
  * Fixed `composer fixtures:load`, which called the uninstalled `hautelook:fixtures:load`
    instead of `doctrine:fixtures:load`.
* [PR-345](https://github.com/itk-dev/economics/pull/345)
  * Updated dependencies.
  * Removed `webpack-notifier` and `.enableBuildNotifications()`, clearing the `uuid` advisory —
    build notifications never reached the desktop from the `node` container anyway.

## [3.8.0] - 2026-08-21

* [PR-343](https://github.com/itk-dev/economics/pull/343)
  * Skipped a worklog whose hours exceed what the signed `INT` `time_spent_seconds` can hold, rather than
    letting the insert fail and stop the whole worklog sync for that run.
* [PR-342](https://github.com/itk-dev/economics/pull/342)
  * Stopped doubling the slash when a data provider's url ends in one, which produced `//APIData/API/…`
    requests and `//errorpage/…` deep links.
    See [ADR 002](docs/adr/002-data-provider-credentials-in-database.md).
* [PR-340](https://github.com/itk-dev/economics/pull/340)
  * Added the `doctrine_ping_connection` middleware, so a worker whose database connection died between
    messages recovers without spending a failed job on it.
  * Recorded why dropping `--failure-limit=1` in PR-327 does not reopen the closed-`EntityManager` failure
    mode the flag guarded. See [ADR 004](docs/adr/004-layered-retry-policy.md).
* [PR-337](https://github.com/itk-dev/economics/pull/337)
  * Corrected the commands documented in `README.md`: the four `app:sync-*` commands are all
    `app:data-providers:sync` with per-entity flags, and the product import is `app:products:import`.
  * Dropped the `.env.local` project-tracker block, whose variables are read nowhere, corrected the three
    invoice variable names, and removed the claim that DAMADoctrineTestBundle isolates tests.
  * Pointed the development, standards, analysis, testing and asset commands at their `task` equivalents,
    and corrected the `code-analysis` description, which advertised Psalm while running PHPStan.
  * Added `CLAUDE.md`, so an agent starts from the Taskfile and the container rather than host `php`, and
    noted that `coding-standards:js:check` covers `assets/` only.
* [PR-327](https://github.com/itk-dev/economics/pull/327)
  * Respaced the `async` transport's `retry_strategy` from 1s/2s/4s to 10s/30s/90s, and made a 4xx other
    than 408/423/425/429 fail immediately instead of consuming a budget it cannot benefit from.
  * Dropped `--failure-limit=1` from the supervisor's `messenger:consume`, which stopped the only worker on
    the first transient error. See [ADR 004](docs/adr/004-layered-retry-policy.md).
  * Bounded Leantime requests with `timeout: 5` and `max_duration: 30` on a client of their own, so nothing
    else inherits them. See [ADR 002](docs/adr/002-data-provider-credentials-in-database.md).
  * The 429s themselves were resolved at the tracker, by raising `LEAN_RATELIMIT_API` to 10000 — nothing in
    this repository could have caused or fixed them.
* [PR-335](https://github.com/itk-dev/economics/pull/335)
  * Stopped `projectRemovedFromDataProvider()` hard-deleting a project that a version, project billing or
    service agreement still points at; it now falls back to the source-deleted mark like the other checks.
    See [ADR 005](docs/adr/005-soft-delete-by-source.md).
* [PR-334](https://github.com/itk-dev/economics/pull/334)
  * Paginated the Leantime delete sync, following [data-api#21](https://github.com/ITK-Leantime/data-api/pull/21):
    `/deleted` now serves one type per request, so `delete()` queues a message per type and pages through them.
  * The delete request sends its timestamp as `deletedAfter` and pages on the endpoint's `deletionId`
    cursor, since deletions are ordered by when they happened.
    See [ADR 003](docs/adr/003-messenger-paged-synchronization.md).
* [PR-326](https://github.com/itk-dev/economics/pull/326)
  * Stopped the pagination cursor in `updateAsJob()` looping on a page it cannot advance past; such a page now
    stops with an error, and the cursor follows the highest usable id on the page rather than the last.
    See [ADR 003](docs/adr/003-messenger-paged-synchronization.md).
* [PR-332](https://github.com/itk-dev/economics/pull/332)
  * CI: stopped every workflow job starting RabbitMQ, which none of them use — jobs now pass `--no-deps`
    and start `mariadb` explicitly, removing the intermittent `rabbit exited (1)` failures.
  * Gave the `rabbit` healthcheck a `start_period`, so its ~12s boot no longer counts against the retry
    budget.
* [PR-325](https://github.com/itk-dev/economics/pull/325)
  * Fixed the Leantime sync halting silently on a single bad row. A row that cannot be mapped, or that a
    handler rejects, is logged and skipped; a dead database still halts the run.
    See [ADR 003](docs/adr/003-messenger-paged-synchronization.md).
  * Made the Leantime result mappers null-safe ahead of
    [data-api#18](https://github.com/ITK-Leantime/data-api/pull/18): a deleted user is attributed to
    `deleted-user-<userId>`, a missing name becomes `(no name) <id>`, and rows with no id are skipped.
  * A `deleted-user-<userId>` attribution no longer overwrites a worker name an earlier sync already stored.
  * Fixed the `/deleted` request sending its timestamp under the wrong key, which made every delete sync pull
    the entire unpaginated deletion history.

## [3.7.0] - 2026-06-26

* [PR-324](https://github.com/itk-dev/economics/pull/324)
  * Added game center with snake
* [PR-303](https://github.com/itk-dev/economics/pull/303)
  * Added nightly safety-net sync cron jobs to both Woodpecker prod configs: five staggered jobs re-sync each
    entity type for the past week with the `modifiedAt` short-circuit bypassed, and a sixth widens the
    deletion window to a week. See [ADR 005](docs/adr/005-soft-delete-by-source.md).
* [PR-322](https://github.com/itk-dev/economics/pull/322)
  * Autoselect external receiver account from client.

## [3.6.1] - 2026-06-23

* DevOps: Added docker compose dependency between phpfpm and rabbit.

## [3.6.0] - 2026-06-23

* [PR-321](https://github.com/itk-dev/economics/pull/321)
  * Removed the invoice description project name check.
* [PR-318](https://github.com/itk-dev/economics/pull/318)
  * Quality-of-life improvements for external invoices.

## [3.5.0] - 2026-05-26

* [PR-315](https://github.com/itk-dev/economics/pull/315)
  * Add tidy-feedback collector module.
* [PR-310](https://github.com/itk-dev/economics/pull/310)
  * Remove dataProvider scoping.
* [PR-264](https://github.com/itk-dev/economics/pull/264)
  * Added cybersecurity report.
* [PR-309](https://github.com/itk-dev/economics/pull/309)
  * Consolidated project and service-agreement fields.
  * Moved the Leantime project link from service agreement to project and rendered it via a Twig helper.
  * Moved git repos from service agreement to project.
  * Added codeowners on project, editable as a multiselect on the project edit form.
  * Added a project API endpoint returning each project with its codeowners and most recent service agreement.
  * Removed the service agreement API endpoint, superseded by the project API endpoint.
  * Removed `LEANTIME_PROJECT_TRACKER_URL`; `leantimeUrl` is now resolved from each project's data provider.

## [3.4.1] - 2026-05-23

* [PR-313](https://github.com/itk-dev/economics/pull/313)
  * Changed supervisor to php 8.4 version.

## [3.4.0] - 2026-05-20

* [PR-311](https://github.com/itk-dev/economics/pull/311)
  * Updated bundles.
* [PR-307](https://github.com/itk-dev/economics/pull/307)
  * Migrated static analysis from Psalm to PHPStan (level 8), now also covering `tests/`.
    See [ADR 009](docs/adr/009-phpstan-level-8-with-frozen-baseline.md).
* [PR-306](https://github.com/itk-dev/economics/pull/306)
  * Excluded `messenger_messages` from Doctrine schema diffing, so the Messenger Doctrine transport manages
    its own table without generating noisy migrations.
    See [ADR 006](docs/adr/006-doctrine-orm-2-and-copenhagen-datetimes.md).
  * Upgraded Symfony from 6.4 to 7.4 LTS, dropping `symfony/proxy-manager-bridge` and the obsolete
    `enable_authenticator_manager` option, and tightening `User::eraseCredentials()` to `: void`.
* [PR-305](https://github.com/itk-dev/economics/pull/305)
  * npm audit fix: bumped `@symfony/webpack-encore` to `^6` and aligned its peer requirements. Removed the
    redundant `markdownlint-cli` npm dep — markdownlint runs via docker compose in CI.
* [PR-304](https://github.com/itk-dev/economics/pull/304)
  * Applied itk-dev templates.
  * Removed Game Center.
  * Removed `prettier-plugin-jsdoc`.
* [PR-302](https://github.com/itk-dev/economics/pull/302)
  * Added `Taskfile.yml` (go-task) wrapping common dev commands as `task <name>`; composer scripts unchanged.
  * Added a minimum test-coverage gate (62%) using a clover report and `rregeer/phpunit-coverage-check`, and
    removed the unused Codecov upload step.
  * Added `task test:coverage:set-threshold -- <value>` to update the threshold across `Taskfile.yml`,
    `composer.json` and `.github/workflows/pr.yml`.
  * Sped up `composer fixtures:load` by disabling DBAL debug middlewares, batching worklog inserts in groups
    of 500, and caching entity references across `clear()`.
  * Fixed `ForecastReportService::getForecastReport()` crashing on worklogs whose issue had epics.
  * Fixed `/admin/invoices/{id}/edit` crashing on entries with no account, by letting
    `InvoiceEntryHelper::getAccountLabel()` accept null.
  * Fixed the `/admin/reports` landing page crash by replacing the stub with a page linking to each report.
  * Aligned `config/packages/security.yaml` with the report controllers: `/admin/reports/*` now requires
    `ROLE_REPORT` instead of `ROLE_ADMIN`.
* [PR-265](https://github.com/itk-dev/economics/pull/265)
  * Add version to issue during sync.

## [3.3.0] - 2026-05-12

* [PR-292](https://github.com/itk-dev/economics/pull/292)
  * Workload report: right-align numbers and round percentages to 1 decimal.
* [PR-290](https://github.com/itk-dev/economics/pull/290)
  * Sort reports alphabetically - unbilled projects report, hour report, invoicing rate report, workload report.

## [3.1.0] - 2026-04-30

* [PR-288](https://github.com/itk-dev/economics/pull/288)
  * Composer.lock cleanup.
* [PR-286](https://github.com/itk-dev/economics/pull/286)
  * Security updates.
* [PR-284](https://github.com/itk-dev/economics/pull/284)
  * Security updates.
* [PR-283](https://github.com/itk-dev/economics/pull/283)
  * Revert supercronic and templates update.
* [PR-282](https://github.com/itk-dev/economics/pull/282)
  * Fixed worklog project not updating when ticket is moved to another project in Leantime.
* [PR-281](https://github.com/itk-dev/economics/pull/281)
  * Service agreements: Styling adjustments, index fields, QoL.
* [PR-280](https://github.com/itk-dev/economics/pull/280)
  * Additional fields for service agreements.

## [3.0.2] - 2026-03-04

* [PR-274](https://github.com/itk-dev/economics/pull/274)
  * Added cron to itk-economics woodpecker setup.

## [3.0.1] - 2026-02-02

* [PR-266](https://github.com/itk-dev/economics/pull/266)
  * Replace symfony scheduler with cron.
  * Fixed issue version and epic synchronization.
  * Fixed issue epic use.
  * Added option to disable modifiedAt check for sync command.
  * Changed invoice epic selector to multiple.

## [3.0.0] - 2026-01-20

* [PR-262](https://github.com/itk-dev/economics/pull/262)
  * Fixed includedProjects query.
* [PR-261](https://github.com/itk-dev/economics/pull/261)
  * In hourReport, get epics on issue via join.
* [PR-259](https://github.com/itk-dev/economics/pull/259)
  * Attach epics to issues during sync.
* [PR-258](https://github.com/itk-dev/economics/pull/258)
  * Skip excluded workers from workload report.

## [2.10.2] - 2025-12-11

* [PR-265](https://github.com/itk-dev/economics/pull/256)
  * Add next year as an option for the planning overview.
* [PR-252](https://github.com/itk-dev/economics/pull/252)
  * Added support for new workers endpoint.
* [PR-253](https://github.com/itk-dev/economics/pull/253)
  * Made worker optional on issue entity.
* [PR-242](https://github.com/itk-dev/economics/pull/242)
  * Changed Leantime data provider to use apidata plugin instead of leantime api.

## [2.10.1] - 2025-11-24

* [PR-250](https://github.com/itk-dev/economics/pull/250)
  * hotfix dataprovider reference

## [2.10.0] - 2025-11-19

* [PR-246](https://github.com/itk-dev/economics/pull/246)
  * Minor api adjustments.
* [PR-243](https://github.com/itk-dev/economics/pull/243)
  * Added CRUD for service agreements and cyber security agreements.
  * Added JSON endpoint for retrieving agreements.
* [PR-240](https://github.com/itk-dev/economics/pull/240)
  * Fixes and optimizations for app:sync command
* [PR-235](https://github.com/itk-dev/economics/pull/235)
  * Increased timeout of nginx.
  * Included archived issues in sync.
  * Template files updated.

## [2.9.4] - 2025-07-10

* [PR-232](https://github.com/itk-dev/economics/pull/232)
  * Leantime synchronization adjustments.

## [2.9.3] - 2025-07-08

* [PR-230](https://github.com/itk-dev/economics/pull/230)
  * Switch to amqp message broker.

## [2.9.2] - 2025-06-30

* [PR-226](https://github.com/itk-dev/economics/pull/226)
  * Upped memory limit for LT-sync.
  * Fixed some composer-related issues.

## [2.9.1] - 2025-05-19

* [PR-225](https://github.com/itk-dev/economics/pull/225)
  * Ensure current week and month shown on dashboard when no time is logged.
  * Update composer dependencies, patch only.

## [2.9.0] - 2025-05-07

* [PR-223](https://github.com/itk-dev/economics/pull/223)
  * Adjust cron sync interval from hourly to daily at midnight.
* [PR-222](https://github.com/itk-dev/economics/pull/222)
  * Add quarter picker for unbilled billable worklogs report.
* [PR-221](https://github.com/itk-dev/economics/pull/221)
  * Remove showKanban stuff from link to leantime to make it faster.

## [2.8.6] - 2025-04-07

* [PR-218](https://github.com/itk-dev/economics/pull/218)
  * Included Done tasks in holiday planning overview.

## [2.8.5] - 2025-04-04

* [PR-216](https://github.com/itk-dev/economics/pull/216)
  * Replaced literals with query parameters in worklog repo.

## [2.8.4] - 2025-04-03

* [PR-214](https://github.com/itk-dev/economics/pull/214)
  * Explicitly set isBilled when synchronizing worklogs.
  * Select isBilled=NULL when getting unbilled billable worklogs.

## [2.8.3] - 2025-03-26

* [PR-212](https://github.com/itk-dev/economics/pull/212)
  * Setup auto deploy (woodpecker) for both prod sites.

## [2.8.2] - 2025-03-21

* [PR-209](https://github.com/itk-dev/economics/pull/209)
  * Refactor dashboard calculations to do SUM in database and limit to days in current year.
* [PR-210](https://github.com/itk-dev/economics/pull/210)
  * Increase php max execution time for supervisor container to allow for LeanTime API rate limit.
  * Update github actions to use docker setup.
  * Update to latest ITK docker setup.

## [2.8.1] - 2025-03-18

* [PR-208](https://github.com/itk-dev/economics/pull/208)
  * Removed extra build.

## [2.8.0] - 2025-02-24

* [PR-206](https://github.com/itk-dev/economics/pull/206)
  * 3947: Added create release GitHub Actions workflow.
* [PR-205](https://github.com/itk-dev/economics/pull/205)
  * 3863: Added lock to synchronization job to avoid executing more than one sync at a time.
  * 3863: Moved queue monitoring to handler instead of command.
* [PR-202](https://github.com/itk-dev/economics/pull/202)
  * 3863: Added holiday planning.
* [PR-201](https://github.com/itk-dev/economics/pull/201)
  * 2299: Added project issue sync button to planning.
* [PR-200](https://github.com/itk-dev/economics/pull/200)
  * 3660: Adds user dashboard.
* [PR-199](https://github.com/itk-dev/economics/pull/199)
  * 2299: Fixed linting of javascript.
* [PR-202](https://github.com/itk-dev/economics/pull/202)
  * Security updates.
* [PR-204](https://github.com/itk-dev/economics/pull/204)
  * 3907: Updating lastSent when running subscriptions.
* [PR-197](https://github.com/itk-dev/economics/pull/197)
  * 2299: Upgraded to php 8.3 and node 20.
* [PR-191](https://github.com/itk-dev/economics/pull/191)
  * 2299: Added project sync component to navigation.
* [PR-195](https://github.com/itk-dev/economics/pull/195)
  * 3602: Added billable unbilled hours report.
* [PR-196](https://github.com/itk-dev/economics/pull/196)
  * 3624: Correctly handling periods when viewing past workload reports.

## [2.7.0] - 2025-01-14

* [PR-194](https://github.com/itk-dev/economics/pull/194)
  * 2299: Added amount to invoices list. Removed data provider.
* [PR-193](https://github.com/itk-dev/economics/pull/193)
  * 2575: Added link to issue on hour report.
* [PR-188](https://github.com/itk-dev/economics/pull/188)
  * 2299: Removed sprint report.

## [2.6.1] - 2025-01-02

## [2.6.0] - 2025-01-02

* [PR-182](https://github.com/itk-dev/economics/pull/182)
  * 2597: Added invoicing rate report.
* [PR-185](https://github.com/itk-dev/economics/pull/186)
  * 2597: Added epic migration command.
* [PR-184](https://github.com/itk-dev/economics/pull/184)
  * 3489: Workload report period averages.
* [PR-183](https://github.com/itk-dev/economics/pull/183)
  * 2597: Added epic relations.
* [PR-187](https://github.com/itk-dev/economics/pull/187)
  * Updated symfony bundles.
* [PR-189](https://github.com/itk-dev/economics/pull/189)
  * Npm audit.
* [PR-187](https://github.com/itk-dev/economics/pull/187)
  * Updated symfony bundles.
* [PR-175](https://github.com/itk-dev/economics/pull/175)
  * 2617: Added forecast report.

## [2.5.3] - 2025-03-17

* [PR-207](https://github.com/itk-dev/economics/pull/207)
  * hotfix: Setup woodpecker workflows.

## [2.5.2] - 2025-03-17

* [PR-207](https://github.com/itk-dev/economics/pull/207)
  * hotfix: Change from yarn to npm for build release

## [2.5.1] - 2024-11-26

* [PR-180](https://github.com/itk-dev/economics/pull/180)
  * hotfix: Corrected from/to date check in hour report.

## [2.5.0] - 2024-10-23

* [PR-173](https://github.com/itk-dev/economics/pull/173)
  * 2663: Workload report loading speed improvement.
* [PR-167](https://github.com/itk-dev/economics/pull/167)
  * 2499: Added worker name in workload report.
* [PR-166](https://github.com/itk-dev/economics/pull/166)
  * 2545: Added total column for workload report.
  * 2545: Fixed average calculation.
* [PR-168](https://github.com/itk-dev/economics/pull/168)
  * Added Game center
* [PR-164](https://github.com/itk-dev/economics/pull/164)
  * 3298: Added report notification subscription

## [2.4.3] - 2024-10-09

* [PR-174](https://github.com/itk-dev/economics/pull/174)
  * Fixed status enum twig rendering.

## [2.4.2] - 2024-09-12

* [PR-163](https://github.com/itk-dev/economics/pull/163)
  * 2454: Hide done tasks in planning overview.
* [PR-159](https://github.com/itk-dev/economics/pull/159)
  * 2396: Added year select to planning overview.
* [PR-158](https://github.com/itk-dev/economics/pull/158)
  * 2299: Fixed isBillable filter for project list.
  * 2299: Removed unused code from planning overviews.
* [PR-157](https://github.com/itk-dev/economics/pull/157)
  * 2299: Npm audit fixes.
* [PR-156](https://github.com/itk-dev/economics/pull/156)
  * 2299: Composer update.
* [PR-155](https://github.com/itk-dev/economics/pull/155)
  * 2294: Added worker name field and added to planning overview.
* [PR-154](https://github.com/itk-dev/economics/pull/154)
  * 2265: Changed X column in external exported csv.

## [2.4.1] - 2024-09-04

* [PR-152](https://github.com/itk-dev/economics/pull/152)
  * 2244: Handling Leantime timestamps when importing.

## [2.4.0] - 2024-08-20

* [PR-149](https://github.com/itk-dev/economics/pull/149)
  * 2096: Set default dataprovider on hourReport.
* [PR-148](https://github.com/itk-dev/economics/pull/148)
  * 2031: Project overview standard settings.
* [PR-147](https://github.com/itk-dev/economics/pull/147)
  * 2033: Sync worklogs from invoice entry.
* [PR-146](https://github.com/itk-dev/economics/pull/146)
  * 2034: Invoice date select continuity.
* [PR-145](https://github.com/itk-dev/economics/pull/145)
  * 2059: Specify workload report week definition.
* [PR-143](https://github.com/itk-dev/economics/pull/143)
  * 2050: Hour-report issue duedate ignore.
* [PR-142](https://github.com/itk-dev/economics/pull/142)
  * 2041: Revise Leantime issue status sync.
* [PR-138](https://github.com/itk-dev/economics/pull/138)
  * 1867: Issue status as enum.
* [PR-135](https://github.com/itk-dev/economics/pull/135)
  * 1772: Removed views.
* [PR-136](https://github.com/itk-dev/economics/pull/136)
  * 1774: Planning view use service.
* [PR-137](https://github.com/itk-dev/economics/pull/137)
  * 1812: Minor hour report improvements.
* [PR-134](https://github.com/itk-dev/economics/pull/134)
  * 1632: Remove team report.
* [PR-133](https://github.com/itk-dev/economics/pull/133)
  * 1742: Simplified hour report form.
* [PR-132](https://github.com/itk-dev/economics/pull/132)
  * 1742: Fixed synchronization issues.
* [PR-128](https://github.com/itk-dev/economics/pull/128)
  * 1595: Added retryable http client decorator for handling rate limiting.
* [PR-117](https://github.com/itk-dev/economics/pull/117)
  * 1211: Added hour report
  * NOTE: APP_DEFAULT_PLANNING_DATA_PROVIDER has been changed to APP_DEFAULT_DATA_PROVIDER. This has to be changed when
    releasing.
* [PR-124](https://github.com/itk-dev/economics/pull/124)
  * 710: Added workload report
* [PR-129](https://github.com/itk-dev/economics/pull/129)
  * 1632: Added invoicing rate view to workload report

## [2.3.3] - 2024-07-10

* [PR-141](https://github.com/itk-dev/economics/pull/141)
  * Data provider stuff

## [2.3.2] - 2024-07-05

* [PR-140](https://github.com/itk-dev/economics/pull/140)
  * 1768: Added link to invoice entry that binds worklog.

## [2.3.1] - 2024-07-05

* [PR-139](https://github.com/itk-dev/economics/pull/139)
  * 1890: Added check that issue exists before adding worklog to database.

## [2.3.0] - 2024-06-03

* [PR-126](https://github.com/itk-dev/economics/pull/126)
  * 1590: Added worklog product as prefix on product invoice entries
* [PR-125](https://github.com/itk-dev/economics/pull/125)
  * 1547: Set account based on invoice entry type
* [PR-123](https://github.com/itk-dev/economics/pull/123)
  * 1544: Allowed invoicing issues with products and no worklogs
* [PR-122](https://github.com/itk-dev/economics/pull/122)
  * 1547: Added invoice entry account selector
* [PR-121](https://github.com/itk-dev/economics/pull/121)
  * 1485: Fixed floating number issues
* [PR-120](https://github.com/itk-dev/economics/pull/120)
  * 1484: Cleaned up worklog cleanup
* [PR-118](https://github.com/itk-dev/economics/pull/118)
  * 1485: Made product quantity floatable

## [2.2.0] - 2024-05-06

* [PR-114](https://github.com/itk-dev/economics/pull/114)
  * 1258: Clean up planning view ui and add scroll to active sprint.
* [PR-112](https://github.com/itk-dev/economics/pull/112)
  * 1280: Simplified planning form. Added default value.
* [PR-113](https://github.com/itk-dev/economics/pull/113)
  * Worklog period filter
* [PR-110](https://github.com/itk-dev/economics/pull/110)
  * 1209: No cost invoices
* [PR-111](https://github.com/itk-dev/economics/pull/111)
  * 1208: Restored exported data column
* [PR-107](https://github.com/itk-dev/economics/pull/107)
  * 1213: Fixed handling of filter value
* [PR-109](https://github.com/itk-dev/economics/pull/109)
  * 1207: Added invoice query
* [PR-108](https://github.com/itk-dev/economics/pull/108)
  * 1208: Changed default sorting of recorded invoices
* [PR-106](https://github.com/itk-dev/economics/pull/106)
  * 1202: Handled worklog deletions
* [PR-115](https://github.com/itk-dev/economics/pull/115)
  * 1270: Planning hoursRemaining source change

## [2.1.2] - 2024-04-16

* [PR-104](https://github.com/itk-dev/economics/pull/104)
  * 1174: Fixed datetime format in Leantime API calls
* [PR-103](https://github.com/itk-dev/economics/pull/103)
  * 1169: Made sure that Leantime issues have at most one version (milestone)
* [PR-102](https://github.com/itk-dev/economics/pull/102)
  * 1157: Updated external billing export

## [2.1.1] - 2024-04-04

* [PR-100](https://github.com/itk-dev/economics/pull/100)
  * 1111: Fixed fetching timesheet data from Leantime

## [2.1.0] - 2024-03-27

* [PR-98](https://github.com/itk-dev/economics/pull/98)
  * Replaced Tom Select with Stimulus
* [PR-97](https://github.com/itk-dev/economics/pull/97)
  * Twig CS Fixer
* [PR-96](https://github.com/itk-dev/economics/pull/96)
  * Miscellaneous fixes
* [PR-86](https://github.com/itk-dev/economics/pull/86)
  * Added products.
* [PR-95](https://github.com/itk-dev/economics/pull/95)
  * Updated bank holiday helper
* [PR-94](https://github.com/itk-dev/economics/pull/94)
  * Updated data in external invoicing
* [PR-93](https://github.com/itk-dev/economics/pull/93)
  * Made price on client optional
* [PR-87](https://github.com/itk-dev/economics/pull/87)
  * Fixed Leantime API request
* [PR-91](https://github.com/itk-dev/economics/pull/91)
  * Updated standard price on clients
* [PR-89](https://github.com/itk-dev/economics/pull/89)
  * Cleaned up Twig templates.
* [PR-88](https://github.com/itk-dev/economics/pull/88)
  * Miscellaneous clean-ups.

## [2.0.0]

* Adds phpunit.
* Adds fixtures.
* Adds project billing tests.
* Changed to using client->versionName to issue->version mapping for project billing.
* Added project lead/mail to project.
* Removed usused fields from account and client.
* Add team report export
* Add open spout extension
* Add choices to views
* Add team report
* Add workers to views
* Add view filtering to management reports
* Add csv export to management reports
* Added view delete protection
* Adds views filtering.
* Adds user administration.
* Added view and related form
* Default to work id worker not longer exists in Leantime worklog sync.
* Added commands to manage data providers.
* Changed how errors are handled in Leantime api calls.
* Modified getSprintReportData to work with Leantime data
* Added project lead to client when syncing projects.
* Remove description from create invoice page.
* Added generate description button to invoice when client is set.
* Fixed texts.
* Fixed classes for choices.js fields and disabled state.
* Added project lead to invoice edit page.
* Changed InvoiceEntry material number and account to be set only at the invoice level.
* Added default account to invoices from environment variable.
* Added check for invoice entries with amount 0 when putting invoice on record.
* Fixed issue with receiver account for project billing.
* Fixed invoices overview sorting. Changed default sorting for invoices on record as by exportedDate.
* Changed monolog config to ignore deprecations.
* Added Leantime specific header to api service.
* Added option to only export internal or external invoices from project billing.
* Added checks for errors before allowing putting project billing on record
* Added error check for invoice entries with 0 amounts
* Make sure all issues are selected in project billing period.
* Refactored error handling.
* Added support for multiple data providers
* Removed project creator for Jira.
* Added client view.
* Added account view.
* Added leantime support for projects and project sync.
* Added week-based planning view, based on issue duedates.
* Fixed minor leantime integration issues.
* Added dataprovider as column in project list.
* Added nested menus and current page highlight in menu.
* Added filters and sorting to client and account viewws.
* Added display names when hiding rows in Planning overview.
* Added a security voter for handling access to Invoice, InvoiceEntry and ProjectBilling.
* Added javascript style linting.
* Removed static from stimulus controller.
* Added data provider to account, client, project_billing and invoice index views.

* RELEASE NOTES:
  * Change name APP_INVOICE_RECEIVER_ACCOUNT to APP_INVOICE_SUPPLIER_ACCOUNT in `.env.local`
  * Set APP_INVOICE_DESCRIPTION_TEMPLATE in `.env.local`
  * Set APP_INVOICE_RECEIVER_DEFAULT_ACCOUNT in `.env.local`
  * Set APP_PROJECT_BILLING_DEFAULT_DESCRIPTION in `.env.local`
  * Migrate to new DataProvider model. The purpose of this is to couple the previous Jira data synchronizations to a
    data provider in the new model.
    * Add a dataProvider for current Jira implementation with the command

    ```sh
    bin/console app:project-tracker:create
    ```

    * Run the following commands to set `data_provider_id` field in the database for existing synced entities.

      Fill in the data from the `.env.local` values for the Jira connection:
      * Name: Jira
      * Url: JIRA_PROJECT_TRACKER_URL
      * Secret: JIRA_PROJECT_TRACKER_USER:JIRA_PROJECT_TRACKER_TOKEN

      NB! Replace 1 with the relevant DataProvider.id if it differs from 1.

    ```sh
    bin/console doctrine:query:sql 'UPDATE account SET data_provider_id = 1';
    bin/console doctrine:query:sql 'UPDATE client SET data_provider_id = 1';
    bin/console doctrine:query:sql 'UPDATE issue SET data_provider_id = 1';
    bin/console doctrine:query:sql 'UPDATE project SET data_provider_id = 1';
    bin/console doctrine:query:sql 'UPDATE version SET data_provider_id = 1';
    bin/console doctrine:query:sql 'UPDATE worklog SET data_provider_id = 1';
    ```

## [1.1.2]

* Changed how project billing is put on record, to allow for finishing a partially
complete process.
* Added exported date to invoices overview.
* Changed project billing period to date fields.
* Aligned date formats.
* Added total amount to invoice.

## [1.1.1]

* Added choices.js to dropdowns with many options.
* Added epic filter to worklog selection page.
* Removed time from period selections on worklog selection page.
* Optimized sync memory usage.
* Composer update to Symfony 6.4.

## [1.1.0]

* Updated api source to use Leantime
* Modified getPlanningData to work with Leantime data
* Changed amount and price field to NumberType instead of IntegerType.
* Added export more options to recorded invoices overview.
* Fixed issue with issue version sync.

## [1.0.4]

* Fixed command to recalculate sums for all invoices by first calculating
  invoice entries.

## [1.0.3]

* Changed redirect after create a manual invoice entry.
* Removed export options when client is not set.
* Added create new buttons to top of invoices and project billing lists.
* Added command to recalculate sums for all invoices.
* Changed datetime form fields to date.
* Fixed select all on worklog list.

## [1.0.2]

* Updated package-lock.json.

## [1.0.1]

* Updated openid-connect to newest version.
* Updated docker-compose files to newest version.

## [1.0.0]

* Added Billing.
* Added migration path from JiraEconomics.
* Added Sprint Report.
* Added Planning.
* Added OIDC login.
* Added Project Billing.
* Added list of issues not included because they lack account in project billing.
* Added Project Billing exported date.
* Added Project sync action.
* Added help text to invoice entry (worklog) type.
* Added publiccode.yml
* Added OpenID Connect Controller
* Updated docker files to the newest version.
* Fixed path bugs.
* Added filtering to lists.
* Added entity model section to readme.
* Fixed sprint report.
* Fixed planning js.
* Cleaned up config files.
* Changed add worklogs button style.
* Fixed filter function for worklogs.
* Updated to latest ITK logo
* Upgraded to latest bundles.
* Fixed budget path.
* Fixed planning js.
* Fixed filtering issue with project overview.
* Changed sprint report form to GET method.
* Fixed worklog select path.
* Optimized worklog select javascript.
* Fixed issues with create project. Javascript has been changed to use stimulus.
  Changed how session is accessed.
* Updated to authorization code flow.
* Changed worklog save button styling to be sticky.

[Unreleased]: https://github.com/itk-dev/economics/compare/3.9.0...HEAD
[3.9.0]: https://github.com/itk-dev/economics/compare/3.8.0...3.9.0
[3.8.0]: https://github.com/itk-dev/economics/compare/3.7.0...3.8.0
[3.7.0]: https://github.com/itk-dev/economics/compare/3.6.0...3.7.0
[3.6.0]: https://github.com/itk-dev/economics/compare/3.5.0...3.6.0
[3.5.0]: https://github.com/itk-dev/economics/compare/3.3.0...3.5.0
[3.3.0]: https://github.com/itk-dev/economics/compare/3.1.0...3.3.0
[3.1.0]: https://github.com/itk-dev/economics/compare/3.0.1...3.1.0
[3.0.1]: https://github.com/itk-dev/economics/compare/3.0.0...3.0.1
[3.0.0]: https://github.com/itk-dev/economics/compare/2.10.2...3.0.0
[2.10.2]: https://github.com/itk-dev/economics/compare/2.10.1...2.10.2
[2.10.1]: https://github.com/itk-dev/economics/compare/2.10.0...2.10.1
[2.10.0]: https://github.com/itk-dev/economics/compare/2.9.4...2.10.0
[2.9.4]: https://github.com/itk-dev/economics/compare/2.9.3...2.9.4
[2.9.3]: https://github.com/itk-dev/economics/compare/2.9.2...2.9.3
[2.9.2]: https://github.com/itk-dev/economics/compare/2.9.0...2.9.2
[2.9.0]: https://github.com/itk-dev/economics/compare/2.8.6...2.9.0
[2.8.6]: https://github.com/itk-dev/economics/compare/2.8.5...2.8.6
[2.8.5]: https://github.com/itk-dev/economics/compare/2.8.4...2.8.5
[2.8.4]: https://github.com/itk-dev/economics/releases/tag/2.8.4
[2.8.3]: https://github.com/itk-dev/economics/releases/tag/2.8.3
[2.8.2]: https://github.com/itk-dev/economics/releases/tag/2.8.2
[2.8.1]: https://github.com/itk-dev/economics/releases/tag/2.8.1
[2.8.0]: https://github.com/itk-dev/economics/releases/tag/2.8.0
[2.7.0]: https://github.com/itk-dev/economics/releases/tag/2.7.0
[2.6.1]: https://github.com/itk-dev/economics/releases/tag/2.6.1
[2.6.0]: https://github.com/itk-dev/economics/releases/tag/2.6.0
[2.5.3]: https://github.com/itk-dev/economics/releases/tag/2.5.3
[2.5.2]: https://github.com/itk-dev/economics/compare/2.5.1...2.5.2
[2.5.1]: https://github.com/itk-dev/economics/compare/2.5.0...2.5.1
[2.5.0]: https://github.com/itk-dev/economics/compare/2.4.2...2.5.0
[2.4.3]: https://github.com/itk-dev/economics/compare/2.4.2...2.4.3
[2.4.2]: https://github.com/itk-dev/economics/compare/2.4.1...2.4.2
[2.4.1]: https://github.com/itk-dev/economics/compare/2.4.0...2.4.1
[2.4.0]: https://github.com/itk-dev/economics/compare/2.3.3...2.4.0
[2.3.3]: https://github.com/itk-dev/economics/compare/2.3.2...2.3.3
[2.3.2]: https://github.com/itk-dev/economics/compare/2.3.1...2.3.2
[2.3.1]: https://github.com/itk-dev/economics/compare/2.3.0...2.3.2
[2.3.0]: https://github.com/itk-dev/economics/compare/2.2.0...2.3.0
[2.2.0]: https://github.com/itk-dev/economics/compare/2.1.2...2.2.0
[2.1.2]: https://github.com/itk-dev/economics/compare/2.1.1...2.1.2
[2.1.1]: https://github.com/itk-dev/economics/compare/2.1.0...2.1.1
[2.1.0]: https://github.com/itk-dev/economics/compare/2.0.0...2.1.0
[2.0.0]: https://github.com/itk-dev/economics/compare/1.1.2...2.0.0
[1.1.2]: https://github.com/itk-dev/economics/compare/1.1.1...1.1.2
[1.1.1]: https://github.com/itk-dev/economics/compare/1.1.0...1.1.1
[1.1.0]: https://github.com/itk-dev/economics/compare/1.0.4...1.1.0
[1.0.4]: https://github.com/itk-dev/economics/compare/1.0.3...1.0.4
[1.0.3]: https://github.com/itk-dev/economics/compare/1.0.2...1.0.3
[1.0.2]: https://github.com/itk-dev/economics/compare/1.0.1...1.0.2
[1.0.1]: https://github.com/itk-dev/economics/compare/1.0.0...1.0.1
[1.0.0]: https://github.com/itk-dev/economics/releases/tag/1.0.0
