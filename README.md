# moodle-ci

Shared GitHub Actions workflows for our Moodle plugins.

Each plugin keeps a short `ci.yml` that calls the workflows of this repository.
The CI logic is maintained here only.

## Contents

| File | Purpose |
|---|---|
| `.github/workflows/plugin-ci.yml` | Reusable workflow: lint, code style, PHPUnit and Behat via `moodle-plugin-ci` |
| `.github/workflows/security.yml` | Reusable workflow: code, dependencies, workflows and secrets security checks |
| `.github/workflows/lint.yml` | Checks this repository: workflows (actionlint, zizmor) and Semgrep rule tests |
| `.github/dependabot.yml` | Weekly updates of the pinned actions |
| `.github/CODEOWNERS` | Mandatory review by the CI maintainers |
| `templates/ci.yml` | File to copy into each plugin |
| `tests/semgrep/` | Test cases for the Moodle Semgrep rules |
| `scripts/test-semgrep-rules.sh` | Runs the Semgrep rule tests |
| `CHANGELOG.md` | Changes for each release |

## Adding the CI to a plugin

1. Copy `templates/ci.yml` to `.github/workflows/ci.yml` in the plugin repository.
2. Replace `Grimwaldun` with the organisation name.
3. Open a PR to the plugin's DEV branch.
4. Once the checks pass, make `ci / Result` and `security / Result` required
   on the `MOODLE_*_DEV` branches only. Do not require them on STABLE, `main`
   or `master`: the CI does not run there, so PRs would stay blocked.

The template runs on PRs to a development branch and on direct pushes to it.
Development branches are named `MOODLE_<version>_DEV` (for example
`MOODLE_405_DEV`, `MOODLE_50X_DEV`). PRs to `MOODLE_*_STABLE`, `main` or
`master` do not run the CI: that code has already been checked on DEV.

- The security checks run on every DEV branch.
- The tests only run when the DEV branch has a supported Moodle version (see
  below). On other DEV branches, they are skipped and `ci / Result` passes.

Every Monday, the security checks also scan `main`, `master` and every
`MOODLE_*_STABLE` branch, to catch newly published vulnerabilities. GitHub runs
scheduled workflows from the repository's default branch only, so the template
must be present on that branch. Remove the `schedule` trigger to disable it.

## Tests and code style (`plugin-ci.yml`)

The workflow selects the Moodle versions from the PR target branch (or the
pushed branch):

| Branch | Tested versions |
|---|---|
| `MOODLE_503_DEV` | Moodle 5.3 |
| `MOODLE_50X_DEV` | Every 5.x version in the list (currently 5.3 only) |
| Other DEV branches (`MOODLE_405_DEV`, `MOODLE_40X_DEV`...) | None: tests skipped |

Combinations currently tested:

| Moodle | PHP | Database | Static checks |
|---|---|---|---|
| 5.3 | 8.3 | PostgreSQL 17 | yes |
| 5.3 | 8.4 | MariaDB 11 | no |

Static checks (lint, phpcs, phpdoc, validate, savepoints, mustache, grunt) run
once per Moodle version. PHPUnit and Behat run on every combination, and only
run the plugin's own tests.

To add a Moodle version, edit the `SUPPORTED` list in `plugin-ci.yml`. The
plugin's `ci.yml` already triggers on every DEV branch.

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

## Security checks (`security.yml`)

| Job | Tool | Fails the build on |
|---|---|---|
| Code (Semgrep) | Semgrep, Moodle rules + `p/php` + `p/javascript` | ERROR findings from the Moodle rules |
| Dependencies | `composer audit`, `npm audit` | Any known vulnerability (npm: high and critical) |
| Workflows (zizmor) | zizmor | Medium or higher findings |
| Secrets | detect-secrets | Any detected credential |

Findings appear as annotations on the PR files and in the job summary.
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

`all-branches` is set by the template for the weekly scan only. The default
`branch-pattern` is `^(main|master|MOODLE_[0-9]{3}_STABLE)$`.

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
renamed workflow), keep the old behaviour working until every plugin has been
updated.

## Repository settings

- **Private repository**: *Settings → Actions → General → Access*, allow access
  from repositories in the organisation.
- **Branch `main`**: every merge applies to all plugins. Require a PR, a review
  from CODEOWNERS and the `actionlint and zizmor` and `Semgrep rules` checks,
  block force pushes, and do not allow administrators to bypass these rules.
