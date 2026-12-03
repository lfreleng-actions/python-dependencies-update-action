<!--
# SPDX-License-Identifier: Apache-2.0
# SPDX-FileCopyrightText: 2025 The Linux Foundation
-->

# 🛠️ Update Python Dependencies

> [!WARNING]
> We have deprecated this action and it receives no further development.
> The maintainers will archive this repository; workflows that reference its
> existing tags or commits will keep working after that. Dependabot now
> does the same job natively: see
> [Migrating to Dependabot](#migrating-to-dependabot).

Updates the dependencies of a Python project and raises pull requests in the
repository containing the required changes/updates. Works for projects using
UV, Poetry, PDM project tooling, or those described using a "Pipfile".

Compatible with modern Python projects described by: pyproject.toml

## python-dependencies-update-action

## Usage Example

<!-- markdownlint-disable MD046 -->

```yaml
steps:
  - name: Update Python dependencies
    uses: lfreleng-actions/python-dependencies-update-action@main
    with:
      token: ${{ secrets.GITHUB_TOKEN }}
```

<!-- markdownlint-enable MD046 -->

## Inputs

<!-- markdownlint-disable MD013 -->

| Variable Name   | Required | Description                                        |
| --------------- | -------- | -------------------------------------------------- |
| token           | True     | Github token with the required permissions         |
| path_prefix     | False    | Directory location containing project code         |
| update_method   | False    | Tool/method used to update dependencies            |
| message         | False    | Commit message and pull request title              |
| sign-off-commit | False    | Whether commit message contains signed-off-by      |
| sign-commits    | False    | Sign commits as github-actions[bot]                |
| exit_on_fail    | False    | Exit with error if no Python project code found    |
| no_checkout     | False    | Don't perform a checkout of the local repository   |
| no_pull_request | False    | Update dependencies without raising a pull request |
| labels          | False    | Labels to apply to the pull request (one per line) |

<!-- markdownlint-enable MD013 -->

## Input Defaults

<!-- markdownlint-disable MD013 -->

| Variable Name   | Default                             |
| --------------- | ----------------------------------- |
| path_prefix     | '.' '                               |
| update_method   | 'auto'                              |
| message         | 'Chore: Update Python dependencies' |
| sign-off-commit | true                                |
| sign-commits    | true                                |
| no_pull_request | false                               |
| labels          | ''                                  |

<!-- markdownlint-enable MD013 -->

## Outputs

| Variable Name    | Description                                       |
| ---------------- | ------------------------------------------------- |
| changes_detected | Whether updating dependencies changed any files   |
| tools_used       | Comma-separated list of the update tools that ran |
| repository_path  | Top level of the git repository holding changes   |

## Token Permissions

The token passed as input requires:

- id-token: write
- pull-requests: write
- repository-projects: write
- contents: write

**Note**: If you use the `labels` input to apply labels to pull requests,
ensure the labels already exist in your repository. The action does not create
new labels and will fail if trying to apply non-existent labels without the
necessary permissions.

## update_method Options

| Value   | Description                                       |
| ------- | ------------------------------------------------- |
| auto    | Auto-detect and run all available tools (default) |
| uv      | Use UV package manager (requires uv.lock)         |
| poetry  | Use Poetry (requires poetry.lock or tool.poetry)  |
| pdm     | Use PDM (requires pdm.lock or tool.pdm)           |
| pip     | Use Pipenv (requires Pipfile)                     |

## Implementation Details

The action supports Python dependency management tools:

**UV**: Modern, fast Python package installer and resolver

- Triggered by: `uv.lock` file exists
- Command: `uv lock --upgrade`

**Poetry**: Popular Python dependency management tool

- Triggered by: `poetry.lock` file exists OR `tool.poetry` in pyproject.toml
- Command: `poetry update`

**PDM**: Modern Python package manager supporting PEP 582

- Triggered by: `pdm.lock` file exists OR `tool.pdm` in pyproject.toml
- Command: `pdm update`

**Pipenv**: Traditional Python package manager using Pipfile

- Triggered by: `Pipfile` exists
- Command: `pipenv lock`

When `update_method: auto` (default), all detected tools run in priority
order. When you specify a tool, that tool executes.

The action consolidates all dependency updates into a single pull request using:

[peter-evans/create-pull-request](https://github.com/peter-evans/create-pull-request)

The pull request targets the git repository containing `path_prefix`. That is
the repository at the workspace root, unless `path_prefix` points to a separate
checkout. That repository must sit inside `$GITHUB_WORKSPACE`.

## Using Labels

The `labels` input allows you to apply labels to the generated pull request.

Provide one label per line, as demonstrated in the example below:

```yaml
steps:
  - name: Update Python dependencies
    uses: lfreleng-actions/python-dependencies-update-action@main
    with:
      token: ${{ secrets.GITHUB_TOKEN }}
      labels: |
        automated
        dependencies
        python
```

If you don't specify any labels, the pull request will have no labels. This
avoids failures that can occur trying to apply non-existent
labels, and provides for usage in repositories where you may not have the
permissions required to add them.

## Migrating to Dependabot

GitHub's Dependabot keeps a Python project's dependencies current and raises
the pull requests itself, from a single configuration file. It needs no
workflow file in the repository and no token.

Choose the Dependabot ecosystem that matches the `update_method` in use:

| `update_method` | This action runs    | Dependabot `package-ecosystem` |
| --------------- | ------------------- | ------------------------------ |
| `uv`            | `uv lock --upgrade` | `uv`                           |
| `poetry`        | `poetry update`     | `pip`                          |
| `pip`           | `pipenv lock`       | `pip`                          |
| `pdm`           | `pdm update`        | none; see [PDM](#pdm) below    |

Dependabot's `pip` ecosystem covers pip, pip-compile, Pipenv and Poetry.

### Configuration example

For a project using uv, add `.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: "uv"
    directory: "/"
    schedule:
      interval: "weekly"
    groups:
      python:
        patterns:
          - "*"
```

How the keys map to this action:

- `package-ecosystem` replaces `update_method`, as the table above shows.
- `directory` replaces `path_prefix`. Dependabot reads it from the root of
  the repository holding the configuration, not from the workflow's workspace.
  Where `path_prefix` pointed at a separate checkout of another repository,
  add the configuration to that repository instead, with `directory` relative
  to its root: `"/"` when the project sits there.
- `schedule` replaces the `schedule:` trigger of the workflow that called
  this action. You can delete that workflow.
- `groups` keeps the single pull request this action raised. Without it,
  Dependabot raises one pull request per dependency.
- `commit-message.prefix` and `labels` replace the `message` and `labels`
  inputs, where a project set them. Dependabot writes the rest of the title.
- `sign-off-commit` and `sign-commits` need no replacement. GitHub signs
  Dependabot's commits, and they carry a `Signed-off-by` trailer.

### Differences

#### PDM

Dependabot does not support PDM. For Python it supports uv, pip, pip-compile,
Pipenv and Poetry. The `pip` ecosystem updates dependencies declared in
PEP 621 form in `pyproject.toml`, but does not rewrite `pdm.lock`. A PDM
project can keep a workflow step of its own that runs `pdm update`, or move
to a tool that Dependabot supports.

#### What gets updated

This action refreshes the whole lock file, transitive packages included,
within the versions the project's manifest allows, and leaves the manifest
unchanged. Dependabot's version updates cover the dependencies the manifest
declares, and may raise the version the manifest asks for. Two options bring
it closer to this action:

- `allow` with `dependency-type: "all"` adds transitive dependencies, for
  both `uv` and `pip`.
- `versioning-strategy`, set to its lock-file value, stops Dependabot from
  editing the manifest and keeps it to the lock file. GitHub's
  [`versioning-strategy` reference](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/dependabot-options-reference#versioning-strategy--)
  lists that value.

#### When releases arrive

This action takes the newest releases available at the moment it runs.
Dependabot holds back a new release for three days by default; set
`cooldown.default-days` to change that delay.
