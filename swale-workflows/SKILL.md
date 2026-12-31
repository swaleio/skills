---
name: swale-workflows
description: "Writes and changes Swale workflow definitions, the YAML files that say which tasks a run starts, in what order and on which compute type, with inputs, expressions, if and for_each tasks, secrets and images from private registries. Use when the user asks to create, edit, review or fix a Swale workflow file."
license: MIT
metadata:
  source: "https://docs.swale.io"
  updated: "2026-12-30"
---

# Swale workflow files

A workflow definition is a YAML file. Its `blocks` hold tasks, and each task that runs a container names a task definition in `uses`. Within a block, `start_on` orders the tasks, and `terminate_on` stops a task once the tasks it lists finish. An `if` task and a `for_each` task run no container: one chooses a block to enter, the other runs a block for each item of a list.

## Writing a workflow file

1. Please read [Workflow definition syntax](https://docs.swale.io/reference/workflow-definition-syntax.md) first. Its upload checks list what makes an upload fail, such as an unknown key, a task key used twice in the workflow, or a `start_on` that names a task in another block.
2. `uses` names a task definition by its address, `<account>/<task-definition>@<version>`, where `<task-definition>` is the name it was published under, not the title in its file.
3. `compute_type` names one of the [compute types](https://docs.swale.io/explanation/core-concepts.md#compute-types), spelled exactly, and a task can set its own.
4. A task's `args` give values to the inputs its task definition declares, and may hold expressions such as `${{inputs.<name>}}` and `${{tasks.<key>.outputs.<name>}}`. [Expression language](https://docs.swale.io/reference/expression-language.md) lists what an expression can read, and [Expression functions](https://docs.swale.io/reference/expression-functions.md) its functions.
5. An expression reads the run's account and project names, and its workflow, run and task IDs, as `${{env.WORKFLOW_ACCOUNT_NAME}}`, `${{env.WORKFLOW_PROJECT_NAME}}`, `${{env.WORKFLOW_ID}}`, `${{env.WORKFLOW_RUN_ID}}` and `${{env.WORKFLOW_TASK_ID}}`, so a workflow need not hardcode them. Every task's container already receives them as [platform variables](https://docs.swale.io/reference/task-definition-syntax.md#platform-variables), so a script reads `"$WORKFLOW_PROJECT_NAME"` with no `env` entry, and an `env` entry with a `WORKFLOW_` name is ignored.
6. For a branch or a loop, [Control flow](https://docs.swale.io/reference/control-flow.md) describes `if` tasks and `for_each` tasks.
7. A secret reaches a task as `${{secrets.<name>}}` in one of its `args` or its `env`. A `${{...}}` in a script's text becomes part of the script, so a value the author does not control is safer in the task's `env`, read in the script as `"$NAME"`. [Use secrets in workflows](https://docs.swale.io/how-to-guides/use-secrets-in-workflows.md) says where the secret comes from.
8. A workflow moves files between a repository and the run's shared workspace with two ready-made task definitions, [`swaleio/swale-pull`](https://hub.swale.io/swaleio/swale-pull) and [`swaleio/swale-push`](https://hub.swale.io/swaleio/swale-push). For the run's own project, their `account` is `${{env.WORKFLOW_ACCOUNT_NAME}}` and their `token` is `${{secrets.WORKFLOW_TOKEN}}`; [Cache files between runs](https://docs.swale.io/how-to-guides/cache-files-between-runs.md) shows both in whole workflows. That token reaches only the run's own project, as [Workflow run token](https://docs.swale.io/reference/permissions-and-restrictions.md#workflow-run-token) describes.
9. `env` declares environment variables on the workflow, a block or a task, and a task gets every level around it, the closest winning. A value a task exports with `WORKFLOW_ENV` reaches a later task's container only when the workflow declares it, as `NAME: ${{env.NAME}}`; [Environment variables](https://docs.swale.io/reference/workflow-definition-syntax.md#environment-variables) gives the rules.
10. `outbound_traffic` with `internet: false` or `tasks: false`, and `workflow_storage` with `read_only` or `none`, limit what a task can reach, on the workflow or on one task, and everything is open without them. `swaleio/swale-pull` and `swaleio/swale-push` fail with the internet off, so in a workflow that turns it off, the tasks that use them set `internet: true`. A run gets no shared workspace, and is not billed for one, only when the workflow itself sets `workflow_storage: none` and no task sets `read_write` or `read_only`. [Outbound traffic](https://docs.swale.io/reference/workflow-definition-syntax.md#outbound-traffic) and [Workflow storage](https://docs.swale.io/reference/workflow-definition-syntax.md#workflow-storage) give the rules.
11. A task whose image is on a private registry gives the credentials to pull it in `image_credentials`; see [Use a task image from a private registry](https://docs.swale.io/how-to-guides/use-a-task-image-from-a-private-registry.md).

To find a task definition to run, the `swale-cli` skill can list the account's own, and public ones are on Swale Hub.

[Examples](https://docs.swale.io/examples.md) holds complete workflows to start from, one page per machine-learning job, each with its whole workflow file.

## When the file is ready

Uploading the file and starting a run are the `swale-cli` skill's work. A task definition the workflow needs that does not exist yet is the `swale-task-definitions` skill's.

## Reading the docs

- Every page but the generated API reference has a Markdown copy at its address with `.md` added (the docs home's is https://docs.swale.io/index.md), and [llms-full.txt](https://docs.swale.io/llms-full.txt) holds the copy of every page [llms.txt](https://docs.swale.io/llms.txt) lists, in one file. Each copy opens with a short note: the page's kind, what it covers, and the CLI reference sections for the commands it uses.
- The generated API reference has no Markdown copies; the [OpenAPI document](https://docs.swale.io/openapi/backend.json) describes the HTTP API.

## Facts that are easy to get wrong, about workflow files

- Every value an expression reads is text: an input set to `false` holds the text `false`, so it is compared with `'false'`.
- A task's `uses` without `@<version>` takes the version published most recently when the workflow is uploaded, and a newer version reaches the workflow only when it is uploaded or imported again.
- A task that declares `terminate_on` has no outputs and exports nothing, since what it writes to `$WORKFLOW_TASK_OUTPUT` and `$WORKFLOW_ENV` is discarded; the tasks that wait on it reach it at `${{tasks.<key>.ip-address}}`.

## Docs pages

Each link opens the page's Markdown copy.

- [Workflow definition syntax](https://docs.swale.io/reference/workflow-definition-syntax.md): Defines a workflow definition's YAML format: its fields, task properties, environment variables, network and storage limits, dependencies and upload checks.
- [Expression language](https://docs.swale.io/reference/expression-language.md): Defines the ${{ }} expression syntax, the values an expression can read, and its operators, literals, property and index access, and truthiness.
- [Expression functions](https://docs.swale.io/reference/expression-functions.md): Lists the functions an expression can call, such as format, contains, startsWith, toJSON and fromJSON, with their arguments and results.
- [Control flow](https://docs.swale.io/reference/control-flow.md): Gives the syntax, rules and run-time behaviour of the if and for_each control tasks, and how they appear in a run's Workflow Graph.
- [Task definition syntax](https://docs.swale.io/reference/task-definition-syntax.md): Defines the Markdown format of a task definition, its frontmatter fields, inputs, outputs, container, environment, runtime storage, versions and visibility.
- [Core concepts](https://docs.swale.io/explanation/core-concepts.md): Swale is made of accounts, projects, repositories, workflows, runs, tasks, task definitions and compute types; this shows how they fit together.
- [How expressions work](https://docs.swale.io/explanation/how-expressions-work.md): Expressions are resolved when each task starts, and every value they read is text, which shapes comparisons and truthiness.
- [How control flow works](https://docs.swale.io/explanation/how-control-flow-works.md): A workflow's tasks are grouped in blocks, and if and for_each tasks run a block inside themselves; this is how outputs and failures cross blocks.
- [Use expressions in task arguments](https://docs.swale.io/how-to-guides/use-expressions-in-task-arguments.md): Pass run inputs, other tasks' outputs, functions and fallbacks into a task's arguments with expressions.
- [Use conditional logic in workflows](https://docs.swale.io/how-to-guides/use-conditional-logic-in-workflows.md): Branch a workflow with an if task, on another task's output or on a run input, and check which branch a run took.
- [Iterate over a list with for_each](https://docs.swale.io/how-to-guides/iterate-over-a-list-with-for-each.md): Run a block of tasks once for each item in a list, from another task's output or a run input, and inspect each iteration.
- [Use secrets in workflows](https://docs.swale.io/how-to-guides/use-secrets-in-workflows.md): Pass a secret to a task's arguments or a script's environment, check that the value is masked in the task's log, and override an account secret for one project.
- [Use a task image from a private registry](https://docs.swale.io/how-to-guides/use-a-task-image-from-a-private-registry.md): Keep a private registry's username and password in secrets, and give a workflow's task the credentials to pull its image.
- [Cache files between runs](https://docs.swale.io/how-to-guides/cache-files-between-runs.md): Use a repository tag as a cache for dependencies and build outputs that a workflow would otherwise rebuild on every run.
- [Import a workflow from GitHub](https://docs.swale.io/how-to-guides/import-workflow-from-github.md): Import a workflow definition from a file in a connected GitHub repository, and re-import it when the file changes.
- [Run your first workflow](https://docs.swale.io/tutorials/run-your-first-workflow.md): Write a workflow that runs your task definition, upload it to your project, start a run, watch it complete, and read the task's log.
- [Examples](https://docs.swale.io/examples.md): Start from a complete workflow for a machine-learning job, with its steps, inputs and output, its workflow file and the commands that run it.

---

These notes match the Swale docs as of 2026-12-30. The pages they link are kept current: where a page and these notes disagree, the page is right, and the user can update the installed skills with `npx skills update`.
