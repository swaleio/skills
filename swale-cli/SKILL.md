---
name: swale-cli
description: "Runs the swale CLI to work with Swale, a platform that runs workflows of containers. Covers checking the login, projects and repositories, pushing and pulling files, tags, uploading workflows, publishing task definition versions, starting, following and canceling workflow runs, reading task logs, and secrets. Use when the user asks to do something on Swale, or to run, check or debug a Swale workflow run."
license: MIT
metadata:
  source: "https://docs.swale.io"
  updated: "2026-12-30"
---

# Swale CLI

Swale runs workflows of containers. With the `swale` CLI an agent can do from a terminal what a user does on Swale: work in projects and repositories, move files, upload workflows, publish task definition versions, and start, follow and cancel runs. A few things only the platform UI does; the credentials notes below name them.

## Before the first command

- If `swale` is not found, [Install the CLI](https://docs.swale.io/reference/install-cli.md) gives the install command for each platform. Please ask the user before installing it.
- `swale account current` prints the account the CLI works in. If the CLI has no login, please ask the user to log in themselves, as the credentials notes below describe.

## Running commands

- An agent's shell is usually not a terminal, so the CLI prompts for nothing: please pass every value a command needs as an option. A delete, a remove, a visibility change or canceling a run also needs `--yes`; please add it only once the user has agreed to that step.
- Every command exits `0` when it succeeds and non-zero when it fails, as [Exit codes](https://docs.swale.io/reference/cli-reference.md#exit-codes) describes. An empty list is a success.
- A command writes its result to standard output and each error to standard error, as a line starting with `Error:`, so the output can be read as the result alone, as [Output and errors](https://docs.swale.io/reference/cli-reference.md#output-and-errors) describes.
- Projects, repositories and task definitions have names; workflows, runs and tasks have IDs. `swale workflow create` prints the new workflow's ID, `swale workflow run start` the run's, and `swale workflow run task list` lists a run's tasks with theirs.
- A secret's value is the user's to give: please ask them to run `swale secret account add` or `swale secret project add` in their own terminal, which asks them for the value, rather than paste it into the chat.
- An unknown command or option can mean the installed CLI is older than these docs; [Install the CLI](https://docs.swale.io/reference/install-cli.md) says how to upgrade each kind of install.

## Files and tags

`swale push <project>/<repo>[:<tag>] --path <path>` uploads files to a repository and `swale pull <project>/<repo>[:<tag>] --path <path>` downloads them, the tag defaulting to `latest`. Pushing to a tag that exists replaces what it holds. A missing repository or tag fails the pull unless it is given `--ignore-not-found`, which makes it a success that pulls nothing; `swale tag delete` takes the same option. [Push and pull files](https://docs.swale.io/how-to-guides/push-and-pull-files.md) and [Manage tags](https://docs.swale.io/how-to-guides/manage-tags.md) cover the rest.

## A run, start to finish

1. `swale workflow create --project-name <project> --file <path>` uploads a workflow file, and `swale workflow update --project-name <project> --workflow-id <id> --file <path>` replaces one uploaded before.
2. `swale workflow run start --project-name <project> --workflow-id <id>` starts a run, with `--input <key>=<value>` for each input to set; the inputs left out take the workflow's defaults.
3. `swale workflow run list --project-name <project> --workflow-id <id>` shows the run's status, and `swale workflow run task list --project-name <project> --workflow-id <id> --run-id <id>` lists its tasks. `swale workflow run wait --project-name <project> --workflow-id <id> --run-id <id>` waits for the run to end and exits `0` only if it ended **Complete**; `--wait` on `swale workflow run start` does the same for the run it starts.
4. `swale workflow run task logs --project-name <project> --workflow-id <id> --run-id <id> --task-id <id> --follow` streams a task's log and exits once the log is complete, or at once if the task has not started yet. [View and stream task logs](https://docs.swale.io/how-to-guides/view-and-stream-task-logs.md) covers the rest.

`swale workflow run cancel --project-name <project> --workflow-id <id> --run-id <id>` cancels a run.

When a run fails, the failed task's log and [Run and task lifecycle](https://docs.swale.io/reference/run-and-task-lifecycle.md) usually say why.

## Writing files

Writing or changing a workflow file is the `swale-workflows` skill's work, and a task definition file the `swale-task-definitions` skill's. They change files only; this skill uploads, publishes and runs what they write.

## Reading the docs

- Every page but the generated API reference has a Markdown copy at its address with `.md` added (the docs home's is https://docs.swale.io/index.md), and [llms-full.txt](https://docs.swale.io/llms-full.txt) holds the copy of every page [llms.txt](https://docs.swale.io/llms.txt) lists, in one file. Each copy opens with a short note: the page's kind, what it covers, and the CLI reference sections for the commands it uses.
- The generated API reference has no Markdown copies; the [OpenAPI document](https://docs.swale.io/openapi/backend.json) describes the HTTP API.

## Facts that are easy to get wrong, about the CLI

- Files reach a repository and leave it only by push and pull: with `swale push` and `swale pull` on a machine or in a CI job, and with the task definitions `swaleio/swale-push` and `swaleio/swale-pull` in a workflow. The platform UI cannot upload or download repository files.
- When `SWALE_ACCOUNT_NAME` and `SWALE_ACCOUNT_TOKEN` are set, every command uses that account and token instead of the ones the CLI stored.
- Without a terminal, the CLI asks for nothing: a command that needs a value or a confirmation fails and says what it needs.
- The [CLI reference](https://docs.swale.io/reference/cli-reference.md) lists every command with its options. Please look an option up there rather than guess it.

## Facts that are easy to get wrong, about task definition files

- A task definition version cannot be changed once it is published, and a version string can be published only once per task definition name, even after it is deleted.
- The `name` in a task definition file's frontmatter is its title. The name in its address, `<account>/<task-definition>@<version>`, which a workflow's `uses` names, is the one `swale task-definition publish --name` gives.

## Please ask the user before

- starting a workflow run, which bills allocated compute;
- publishing a task definition version, which can never be changed or published again;
- pushing or pulling files;
- deleting anything;
- making a task definition public;
- changing an organization's members or teams, or anything about billing.

## Credentials

- Please never ask the user to paste a personal access token into the chat. The user can set the account name and token in the environment as `SWALE_ACCOUNT_NAME` and `SWALE_ACCOUNT_TOKEN`, or run `swale login` in their own terminal, which asks for the token without showing it.
- Some actions can be done only in the platform UI: registering and, once signed in, adding a payment method, managing personal access tokens, and changing the account's email or password.

## Docs pages

Each link opens the page's Markdown copy.

- [Install the CLI](https://docs.swale.io/reference/install-cli.md): Install the Swale CLI with the installer, Homebrew, npm, a downloaded binary, GitHub Actions or a container, and verify what you downloaded.
- [Log in with the CLI](https://docs.swale.io/tutorials/log-in-with-the-cli.md): Create a personal access token in the platform UI and use it to log the CLI in to your account.
- [CLI reference](https://docs.swale.io/reference/cli-reference.md): Lists every Swale CLI command with its arguments and options, plus the repository target format, environment variables, prompts, output and errors, and exit codes.
- [Switch between accounts](https://docs.swale.io/how-to-guides/switch-between-accounts.md): Move between your personal account and the organizations you belong to, in the platform UI and in the CLI.
- [Create and manage projects](https://docs.swale.io/how-to-guides/create-and-manage-projects.md): Create, list, rename, delete and restore projects, and change the workflow storage size a project's runs get.
- [Create and manage repositories](https://docs.swale.io/how-to-guides/create-and-manage-repositories.md): Create, list, delete and restore the repositories that keep a project's files.
- [Push and pull files](https://docs.swale.io/how-to-guides/push-and-pull-files.md): Upload files from your machine to a repository tag with swale push, and download a tag's files with swale pull.
- [Manage tags](https://docs.swale.io/how-to-guides/manage-tags.md): List a repository's tags, point a new tag at an existing snapshot, replace a tag, and delete one.
- [Create and manage workflows](https://docs.swale.io/how-to-guides/create-and-manage-workflows.md): Create a workflow from a YAML file, replace its definition with a new file, check what was saved, and delete a workflow.
- [Create and manage task definitions](https://docs.swale.io/how-to-guides/create-and-manage-task-definitions.md): Create a task definition, publish versions, list and inspect them, make one public or private, and delete a version or a whole task definition.
- [Start and manage workflow runs](https://docs.swale.io/how-to-guides/start-and-manage-workflow-runs.md): Start a run of a workflow with its inputs, follow its tasks as they run, wait for it to end, cancel it, and delete it once it has ended.
- [View and stream task logs](https://docs.swale.io/how-to-guides/view-and-stream-task-logs.md): Read a task's log in the platform UI, or fetch and follow it live with the CLI.
- [Manage account secrets](https://docs.swale.io/how-to-guides/manage-account-secrets.md): Create, list, update and delete account secrets, and choose which of the account's projects may use each one.
- [Manage project secrets](https://docs.swale.io/how-to-guides/manage-project-secrets.md): Create, list, update and delete a project's own secrets, and see which account secrets the project can use.
- [Run and task lifecycle](https://docs.swale.io/reference/run-and-task-lifecycle.md): Runs and tasks move through nine statuses; this lists what each means, how failure and canceling spread, and when compute and storage are measured.
- [Limits and quotas](https://docs.swale.io/reference/limits-and-quotas.md): Lists how many runs and tasks an account can have going at once, how long a task waits for room, and the size and name limits.
- [Billing](https://docs.swale.io/reference/billing.md): Lists each billed dimension's unit and price, what each billing status blocks, when usage is invoiced, and what deleting content or an account does to billing.

---

These notes match the Swale docs as of 2026-12-30. The pages they link are kept current: where a page and these notes disagree, the page is right, and the user can update the installed skills with `npx skills update`.
