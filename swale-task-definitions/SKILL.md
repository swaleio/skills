---
name: swale-task-definitions
description: "Writes Swale task definitions, the Markdown files whose YAML frontmatter declares a task's inputs, outputs and the container it runs, and chooses the version to publish one as. Use when the user asks to create, change or review a Swale task definition, or to turn a container image into a task a Swale workflow can run."
license: MIT
metadata:
  source: "https://docs.swale.io"
  updated: "2026-12-15"
---

# Swale task definition files

A task definition is a Markdown file: YAML frontmatter that gives the task a title and a summary and declares its `inputs`, its `outputs` and the container it runs (`exec`), then a Markdown body that documents the task for people. A workflow runs it as `<account>/<task-definition>@<version>`, where `<task-definition>` is the name it is published under, not its frontmatter `name`.

## Writing a task definition file

1. Please read [Task definition syntax](https://docs.swale.io/reference/task-definition-syntax.md) first; [Create a task definition](https://docs.swale.io/tutorials/create-a-task-definition.md) walks through a small one.
2. `name` and `description` are required and the body cannot be empty; [Frontmatter fields](https://docs.swale.io/reference/task-definition-syntax.md#frontmatter-fields) gives their limits.
3. Inside `exec`, `${{inputs.<name>}}` reads an input, and the container also receives each input as an `INPUT_<UPPER_SNAKE_CASE_NAME>` environment variable. `exec` resolves the definition's own inputs and nothing else, so an expression there that reads anything more, such as `${{env.WORKFLOW_PROJECT_NAME}}` or a secret, is refused when the version is published; a value the task needs from the workflow is an input the workflow passes, as [What resolves inside `exec`](https://docs.swale.io/reference/task-definition-syntax.md#what-resolves-inside-exec) describes.
4. Files go under `$WORKFLOW_STORAGE`, which the run's tasks share, or `$WORKFLOW_TASK_STORAGE`, the task's own, never at a fixed absolute path. [Runtime storage](https://docs.swale.io/reference/task-definition-syntax.md#runtime-storage) says which to choose. A command reads these and the other [platform variables](https://docs.swale.io/reference/task-definition-syntax.md#platform-variables), such as the run's project name, from its shell, as in `swale pull "$WORKFLOW_PROJECT_NAME/cache:latest" --path "$WORKFLOW_TASK_STORAGE/cache" --ignore-not-found`, where `--ignore-not-found` lets the first run, before anything is saved, pull nothing instead of failing.
5. A command that runs the CLI, such as that `swale pull`, needs the account name and the workflow run token: the definition declares both as inputs and sets them in `exec.env` as `SWALE_ACCOUNT_NAME` and `SWALE_ACCOUNT_TOKEN`, where the CLI reads them, and the workflow passes `${{env.WORKFLOW_ACCOUNT_NAME}}` and `${{secrets.WORKFLOW_TOKEN}}`. [Give the task the CLI's credentials](https://docs.swale.io/how-to-guides/cache-files-between-runs.md#give-the-task-the-clis-credentials) shows both files.
6. A task emits a declared output by appending a `key=value` line to the file `$WORKFLOW_TASK_OUTPUT` names. An undeclared key fails the task.
7. The workflow, not the task definition, gives the credentials for an image on a private registry; see [Use a task image from a private registry](https://docs.swale.io/how-to-guides/use-a-task-image-from-a-private-registry.md).

## Choosing a version

A changed file is a new version, such as `1.0.1` or `1.1.0` after `1.0.0`. Dotted versions such as `1.0.0` are the recommended form, and [Versioning](https://docs.swale.io/reference/task-definition-syntax.md#versioning) gives the characters a version may use. The `swale-cli` skill can list the versions already published.

## When the file is ready

Publishing the file and making the task definition public or private are the `swale-cli` skill's work. A workflow that runs it is the `swale-workflows` skill's.

## Reading the docs

- Every page but the generated API reference has a Markdown copy at its address with `.md` added (the docs home's is https://docs.swale.io/index.md), and [llms-full.txt](https://docs.swale.io/llms-full.txt) holds the copy of every page [llms.txt](https://docs.swale.io/llms.txt) lists, in one file. Each copy opens with a short note: the page's kind, what it covers, and the CLI reference sections for the commands it uses.
- The generated API reference has no Markdown copies; the [OpenAPI document](https://docs.swale.io/openapi/backend.json) describes the HTTP API.

## Facts that are easy to get wrong, about task definition files

- A task definition version cannot be changed once it is published, and a version string can be published only once per task definition name, even after it is deleted.
- The `name` in a task definition file's frontmatter is its title. The name in its address, `<account>/<task-definition>@<version>`, which a workflow's `uses` names, is the one `swale task-definition publish --name` gives.

## Docs pages

Each link opens the page's Markdown copy.

- [Task definition syntax](https://docs.swale.io/reference/task-definition-syntax.md): Defines the Markdown format of a task definition, its frontmatter fields, inputs, outputs, container, environment, runtime storage, versions and visibility.
- [Create a task definition](https://docs.swale.io/tutorials/create-a-task-definition.md): Write a task definition file that runs a container and returns an output, and publish its first version in your account, ready for your first workflow.
- [Create and manage task definitions](https://docs.swale.io/how-to-guides/create-and-manage-task-definitions.md): Create a task definition, publish versions, list and inspect them, make one public or private, and delete a version or a whole task definition.
- [Cache files between runs](https://docs.swale.io/how-to-guides/cache-files-between-runs.md): Use a repository tag as a cache for dependencies and build outputs that a workflow would otherwise rebuild on every run.
- [Use a task image from a private registry](https://docs.swale.io/how-to-guides/use-a-task-image-from-a-private-registry.md): Keep a private registry's username and password in secrets, and give a workflow's task the credentials to pull its image.

---

These notes match the Swale docs as of 2026-12-15. The pages they link are kept current: where a page and these notes disagree, the page is right, and the user can update the installed skills with `npx skills update`.
