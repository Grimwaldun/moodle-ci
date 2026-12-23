# Changelog

All notable changes to this repository are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

Plugins always run the latest version from `main` (`@main`): every merge
applies immediately. Entries are therefore grouped by merge date instead of
version number. Add new entries at the top, under the date of the merge.

## 2026-12-23 (evening)

### Fixed

- `plugin-ci.yml`: PHPUnit failed with "No filter is configured, code coverage
  will not be processed" when the plugin's `phpunit.xml` has no `<source>`
  section. The coverage is now skipped with a warning in that case.

### Removed

- `rulesets/` and `slack/`: the branch rulesets and the Slack app (Munin) are
  not part of the CI. They are kept outside this repository.
- `notify-slack.yml` and the `notify` job of the template: Slack notifications
  are put aside for now. The workflow is kept with the Slack app, outside this
  repository.

## 2026-12-23 (late afternoon)

### Added

- `slack/`: manifest and icon of `Munin`, the Slack app, setup guide, and
  an example message.

### Changed

- `notify-slack.yml`: Block Kit message with a header, the status of each
  check, the failed jobs grouped by branch with links to their logs, and
  buttons to the run, the Security tab and the repository. Needs
  `actions: read`, granted by the template.

## 2026-12-23 (afternoon)

### Changed

- PRs from DEV to release branches (`MOODLE_*_STABLE`, `main`, `master`) are
  never blocked. `release-check.yml` only shows warnings and always passes.
  `version-check.yml` turns every issue into a warning on release PRs, and
  still blocks DEV PRs on errors.
- `rulesets/release-branches.json`: no required checks.
- Organisation name set to `Grimwaldun`, and `actions/checkout` updated to
  v7.0.1.

## 2026-12-23

### Added

- `release-check.yml`: checks PRs to `MOODLE_*_STABLE`, `main` and `master`.
  The PR must come from a matching DEV branch of the same repository, and
  `ci / Result` and `security / Result` must have passed on its last commit.
- `version-check.yml`: checks `version.php` on every PR (version increase,
  `requires`, `supported`, `maturity`, `release`).
- `notify-slack.yml`: Slack message when the weekly run fails
  (`SLACK_WEBHOOK_URL` secret).
- `plugin-ci.yml`: `all-branches` and `branch-pattern` inputs, to test every
  release branch with its own Moodle versions.
- `plugin-ci.yml`: PHPUnit coverage (pcov) on the static checks row, shown in
  the job summary.
- `plugin-ci.yml`: weekly cache of the Composer and npm downloads.
- `security.yml`: on the weekly run, Semgrep and zizmor findings are sent to
  the Security tab, and the public logs only show counts.

### Changed

- `templates/ci.yml`: also runs on PRs to release branches (`release` and
  `version` checks only), adds the `version` check to DEV PRs, and moves the
  weekly run to Friday 04:17 UTC, after Moodle's Thursday weekly builds. The
  weekly run now also runs the tests on every release branch, and notifies
  Slack on failure.
- `rulesets/`: `version / Result` is required on DEV and release branches,
  `release / Result` on release branches (changed in the afternoon: no
  required checks on release branches).
- `rulesets/`: repository admins can bypass the rules, for PR merges only.

## 2026-12-22

### Added

- `plugin-ci.yml`: reusable workflow running `moodle-plugin-ci` (PHP lint,
  phpmd, phpcs, phpdoc, validate, savepoints, mustache, grunt, PHPUnit and
  Behat).
  - The Moodle versions are selected from the target branch
    (`MOODLE_503_DEV`, `MOODLE_50X_DEV`). Tests are skipped on branches
    without a supported version.
  - Moodle 5.3 tested with PHP 8.3 / PostgreSQL 17 and PHP 8.4 / MariaDB 11.
  - Static checks run once per Moodle version.
  - Single `Result` status to require in branch protection.
- `security.yml`: reusable workflow for security checks.
  - Semgrep with Moodle-specific rules (SQL injection, XSS, missing login or
    sesskey checks, dangerous functions, unescaped Mustache output, unsafe
    JavaScript) and the `p/php` and `p/javascript` community rules.
  - Audit of `composer.lock` and `package-lock.json`.
  - Audit of the plugin's workflows with zizmor.
  - Secrets detection with detect-secrets.
  - `strict` and `exclude` inputs.
  - `all-branches` and `branch-pattern` inputs, to scan `main`, `master` and
    every `MOODLE_*_STABLE` branch.
  - Single `Result` status to require in branch protection.
- `templates/ci.yml`: workflow to copy into each plugin. Runs on PRs to
  `MOODLE_*_DEV` branches and on direct pushes to them, with a weekly
  security scan of `main`, `master` and `MOODLE_*_STABLE`, and manual runs
  from the Actions tab.
- `lint.yml`: actionlint and zizmor on this repository's workflows, and tests
  of the Semgrep rules (`tests/semgrep`, `scripts/test-semgrep-rules.sh`).
- Dependabot updates of the pinned actions, and CODEOWNERS.
- `rulesets/`: branch rulesets for plugin repositories (DEV and release
  branches), with import instructions.