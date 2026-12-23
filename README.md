# moodle-ci

Shared GitHub Actions workflows for our Moodle plugins.

Each plugin keeps a short `ci.yml` that calls the workflows of this repository.
The CI logic is maintained here only.

## Contents

| File | Purpose |
|---|---|
| `.github/workflows/plugin-ci.yml` | Reusable workflow: lint, code style, PHPUnit (with coverage) and Behat via `moodle-plugin-ci` |
| `.github/workflows/security.yml` | Reusable workflow: code, dependencies, workflows and secrets security checks |
| `.github/workflows/version-check.yml` | Reusable workflow: `version.php` checks on PRs |
| `.github/workflows/release-check.yml` | Reusable workflow: checks on PRs to release branches |
| `.github/workflows/lint.yml` | Checks this repository: workflows (actionlint, zizmor) and Semgrep rule tests |
| `.github/dependabot.yml` | Weekly updates of the pinned actions |
| `.github/CODEOWNERS` | Mandatory review by the CI maintainers |
| `templates/ci.yml` | File to copy into each plugin |
| `tests/semgrep/` | Test cases for the Moodle Semgrep rules |
| `scripts/test-semgrep-rules.sh` | Runs the Semgrep rule tests |
| `CHANGELOG.md` | Changes by merge date |

## Adding the CI to a plugin

1. Copy `templates/ci.yml` to `.github/workflows/ci.yml` in the plugin
   repository, on the default branch (`master` or `main`) and on every DEV
   branch.
2. Replace `Grimwaldun` with the organisation name.
3. Open a PR to the plugin's DEV branch.
4. Once the checks have run at least once, protect the branches with
   rulesets (kept outside this repository). The checks to require on
   `MOODLE_*_DEV` branches are `ci / Result`, `security / Result` and
   `version / Result`. Release branches must not require any check: the
   `release` and `version` checks only show warnings there.

## When each check runs

Development branches are named `MOODLE_<version>_DEV` (for example
`MOODLE_405_DEV`, `MOODLE_50X_DEV`). Release branches are `MOODLE_*_STABLE`,
`main` and `master`.

| Event | Checks |
|---|---|
| PR to a DEV branch | `ci`, `security`, `version` |
| Push to a DEV branch | `ci`, `security` |
| PR to a release branch | `release`, `version` |
| Weekly run (Friday) | `ci` and `security` on every release branch |
| Manual run (*Actions* tab, *Run workflow*) | `ci`, `security` on the chosen branch |

The tests only run when the branch has a supported Moodle version (see below).
On other branches, they are skipped and `ci / Result` passes.

GitHub runs scheduled workflows and shows the *Run workflow* button from the
repository's default branch only, so the template must be present on that
branch.

### Weekly run

Moodle publishes weekly builds of its stable branches on Thursdays, and minor
releases (every two months) with a weekly build in the days before. The weekly
run starts every Friday at 04:17 UTC, so each release branch is tested against
the latest Moodle code:

- `ci`: full tests on `main`, `master` and every `MOODLE_*_STABLE` branch, each
  with the Moodle versions of its branch. Branches without a supported version
  are skipped.
- `security`: security checks on the same branches. Semgrep and zizmor findings
  go to the *Security* tab (*Code scanning*), visible to maintainers only: the
  workflow logs of a public repository are public, so they only show counts.

To change the day or time, edit the `cron` line of the plugin's `ci.yml`.

## Tests and code style (`plugin-ci.yml`)

The workflow selects the Moodle versions from the PR target branch (or the
pushed branch):

| Branch | Tested versions |
|---|---|
| `MOODLE_503_DEV`, `MOODLE_503_STABLE` | Moodle 5.3 |
| `MOODLE_50X_DEV` | Every 5.x version in the list (currently 5.3 only) |
| `main`, `master` | The whole list |
| Other branches (`MOODLE_405_DEV`, `MOODLE_501_STABLE`...) | None: tests skipped |

Combinations currently tested:

| Moodle | PHP | Database | Static checks and coverage |
|---|---|---|---|
| 5.3 | 8.3 | PostgreSQL 17 | yes |
| 5.3 | 8.4 | MariaDB 11 | no |

Static checks (lint, phpcs, phpdoc, validate, savepoints, mustache, grunt) run
once per Moodle version. PHPUnit and Behat run on every combination, and only
run the plugin's own tests.

- **Coverage**: PHPUnit measures code coverage (pcov) on the static checks
  row. The percentage of lines and methods appears in the job summary. It is
  informational and never fails the build.
  A `phpunit.xml` kept in the plugin must list the files to measure in a
  `<source>` section, or the coverage is skipped with a warning:

  ```xml
  <source>
    <include>
      <directory suffix=".php">.</directory>
    </include>
    <exclude>
      <directory>tests</directory>
      <directory>lang</directory>
      <directory>vendor</directory>
    </exclude>
  </source>
  ```
- **Cache**: downloaded Composer and npm packages are cached for one week per
  PHP / Moodle combination. Packages are still installed from the lock files.
  Caches can be deleted in the plugin's *Actions* tab, *Caches*.

### Adding a Moodle version

1. Add the rows to the `SUPPORTED` list in `plugin-ci.yml`.
2. Add the first build number of the version (`$version` of its `X.Y.0`
   release, rounded down) to `MOODLE_VERSIONS` in `version-check.yml`.

### Plugin requirements

- **Behat**: only scenarios tagged with the plugin component (for example
  `@block_mylastforummessages`) are run. Put the tag at the top of each
  `.feature` file.
- **PHPUnit**: if the plugin contains a `phpunit.xml`, it is used as is.
  It must only target the plugin's `tests/` folder and be valid for Moodle 5.3.
  Otherwise, a config limited to the plugin is generated during the CI.
  To regenerate it on a Moodle 5.3 install:
  `php admin/tool/phpunit/cli/util.php --buildcomponentconfigs`
- **Code style**: `moodle-plugin-ci phpcbf` fixes most phpcs errors automatically.

## version.php checks (`version-check.yml`)

Runs on every PR and compares `version.php` with the target branch. Errors
block DEV PRs only: on release PRs, every issue is a warning and the merge is
always possible.

| Check | DEV PR | Release PR |
|---|---|---|
| `component` and `version` are set, `component` unchanged | error | warning |
| `version` is not lower than on the target branch | error | warning |
| `version` increased when `db/` changes | error | warning |
| `version` increased when other code changes | warning | warning |
| `requires` not newer than the branch's Moodle version | error | warning |
| `requires` not older than the branch's Moodle version | warning | warning |
| `supported` includes the branch, if set | warning | warning |
| `maturity` is `MATURITY_STABLE` | - | warning |
| `release` is set | - | warning |

Changes to `tests/`, `.github/`, Markdown files and git config files do not
need a new version.

## Release PRs (`release-check.yml`)

The full CI does not run on PRs to release branches: their code has already
been checked on a DEV branch. `release / Result` checks that:

- the PR comes from a DEV branch of the same repository, not from a fork;
- `MOODLE_503_STABLE` gets `MOODLE_503_DEV` or `MOODLE_50X_DEV`; `main` and
  `master` accept any DEV branch;
- `ci / Result` and `security / Result` passed on the PR's last commit, on the
  DEV branch.

It never blocks the merge: issues appear as warnings on the PR and in the job
summary, and the check always passes. Read them before merging. If the DEV CI
was still running when the PR was opened, re-run the check to refresh them.

## Security checks (`security.yml`)

| Job | Tool | Fails the build on |
|---|---|---|
| Code (Semgrep) | Semgrep, Moodle rules + `p/php` + `p/javascript` | ERROR findings from the Moodle rules |
| Dependencies | `composer audit`, `npm audit` | Any known vulnerability (npm: high and critical) |
| Workflows (zizmor) | zizmor | Medium or higher findings |
| Secrets | detect-secrets | Any detected credential |

On PRs, findings appear as annotations on the PR files and in the job summary.
On the weekly run, see [Weekly run](#weekly-run).

`tests/`, `amd/build/`, `yui/build/`, `vendor/` and `node_modules/` are not
scanned by Semgrep. Only the build and third-party folders are skipped by the
secrets scan.

### Moodle rules

| Rule | Severity | Detects |
|---|---|---|
| `moodle-sql-injection` | ERROR | Request parameter (other than PARAM_INT, PARAM_ALPHA...) inside a SQL string |
| `moodle-xss` | ERROR | PARAM_RAW / PARAM_CLEANHTML value printed without `s()` or `format_*()` |
| `moodle-code-execution` | ERROR | `eval`, `create_function`, `assert`, `extract($_GET)` |
| `moodle-unserialize` | ERROR | `unserialize()` without `allowed_classes => false` |
| `moodle-js-eval` | ERROR | `eval`, `new Function`, string `setTimeout` in JavaScript |
| `moodle-missing-login` | WARNING | Page loading `config.php` without `require_login()` or equivalent |
| `moodle-missing-sesskey` | WARNING | Data change in a page without `require_sesskey()` or a moodleform |
| `moodle-superglobal` | WARNING | `$_GET`, `$_POST`, `$_REQUEST`, `$_COOKIE` |
| `moodle-command-execution` | WARNING | `exec`, `shell_exec`, `system`... |
| `moodle-mustache-unescaped` | WARNING | `{{{ }}}` in templates |
| `moodle-js-html-injection` | WARNING | `innerHTML`, `insertAdjacentHTML`, jQuery `.html()` with dynamic content |
| `moodle-param-raw` | INFO | `PARAM_RAW` parameters |

The rules use static analysis: they can miss issues and report false
positives. They do not replace a review of capabilities and access checks.

### Ignoring a false positive

After review, add a comment on the reported line or the line above:

```php
// nosemgrep: moodle-missing-login -- Public page, no user data.
require(__DIR__ . '/../../config.php');
```

For the secrets scan, add `pragma: allowlist secret` in a comment on the
reported line.

### Inputs

```yaml
security:
  uses: Grimwaldun/moodle-ci/.github/workflows/security.yml@main
  with:
    strict: true                      # Also fail on community rule ERRORs.
    exclude: "classes/vendor lib/js"  # Extra paths to skip.
    all-branches: true                # Scan every branch matching branch-pattern.
    branch-pattern: "^(main|MOODLE_[0-9]{3}_STABLE)$"
```

`all-branches` is set by the template for the weekly run only. The default
`branch-pattern` is `^(main|master|MOODLE_[0-9]{3}_STABLE)$`. The same two
inputs exist in `plugin-ci.yml`.

The caller must grant `security-events: write` and `actions: read` to the
security job, as the template does.

### Changing the Moodle rules

The rules are embedded in `security.yml` (step `Write Moodle rules`), so that
plugins do not need access to this repository at run time. For every change:

1. Edit the rules in `security.yml`.
2. Add or update the test cases in `tests/semgrep/`: `ruleid: <rule>` when a
   finding is expected on the next line, `ok: <rule>` when none is expected.
3. Run the tests:

   ```sh
   python3 -m venv .venv && .venv/bin/pip install semgrep pyyaml
   PATH=".venv/bin:$PATH" scripts/test-semgrep-rules.sh
   ```

New rules should start as WARNING, and move to ERROR once they produce no
false positives on our plugins.

## Releasing a change

Plugins call the workflows with `@main`: every change merged to `main` applies
immediately to all plugins, from their next run. A mistake on `main` breaks the
CI of every plugin at once, so:

1. Work on a branch and open a PR. The `Lint` checks must pass.
2. Test the branch on one plugin before merging, by pointing its `ci.yml` to
   the branch (do not merge that change in the plugin):
   `uses: Grimwaldun/moodle-ci/.github/workflows/plugin-ci.yml@my-branch`
3. Add an entry under today's date in `CHANGELOG.md`.
4. Merge. To undo a change, revert its commit on `main`.

For a change that requires an update in the plugins (a new required input, a
renamed workflow, a new job in the template), keep the old behaviour working
until every plugin has been updated.

## Repository settings

- **Visibility**: public. Public plugin repositories cannot call workflows from
  a private repository.
- **Branch `main`**: every merge applies to all plugins. Require a PR, a review
  from CODEOWNERS and the `actionlint and zizmor` and `Semgrep rules` checks,
  block force pushes, and do not allow administrators to bypass these rules.
- **Fork PRs**: *Settings -> Actions -> General*, require approval for outside
  collaborators.