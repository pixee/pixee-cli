---
name: pixee-workflow
description: "List, create, update, run, and delete Pixee workflows on a repository or a project with partial-update semantics across event kinds."
license: Apache-2.0
compatibility: Requires the pixee CLI binary on PATH
metadata:
  version: 1.2.0
  openclaw:
    category: "developer-tools"
    requires:
      bins:
        - pixee
    cliHelp: "pixee workflow --help"
---

# pixee workflow

> **PREREQUISITES:** Read `../pixee-shared/SKILL.md` for global flags, exit codes, and error
> handling, `../pixee-auth/SKILL.md` if authentication needs to be configured, and
> `../pixee-repo/SKILL.md` for the `--repo` resolution protocol. `--project` resolves the same
> way: a UUID is fetched directly, and a name must equal one project's name, ignoring case
> (project names are unique ignoring case). A name no project equals exits 3 with
> `No project named '<name>' found`; when some project names contain it, the error goes on to list
> them as `name<TAB>id` lines, so retry with one of those. `pixee project list --name <pattern>`
> lists projects with their ids. This skill requires pixee 0.24.0 or later (`pixee --version`).
> Older binaries predate project workflows: `create --project` fails with
> `required option '--repo <name-or-uuid>' not specified`, `list --project` with
> `unknown option '--project'`, and `--unset branch` as an unknown field. Any of these means
> upgrade the CLI (`brew upgrade pixee`, or see Installation in `pixee-shared`), not fall back to
> one workflow per repository. A server too old to serve run history answers
> `view --expand runs` with a 405.

`pixee workflow` manages Pixee workflows: list, view, create, update, run, and delete. A
**repository workflow** is defined on one repository and runs on it, while a **project workflow**
is defined on a project and runs on every repository in the project, including ones that join
later; a repository that leaves the project stops running the project's workflows.

Every enabled workflow that matches a scan runs, at either level, and each starts its own analysis.
A repository and its project that both have a workflow for the same tool and branch analyze that
scan twice. Compare what each workflow matches, not its branch text: an omitted branch (the
default branch), `*`, and the default branch's literal name all match scans on the default branch.
So to give every repository in a project the same workflow, create one project workflow with
`--project`, not one per repository. Then retire the repository workflows it replaces, following
[Replacing repository workflows](#replacing-repository-workflows-with-a-project-workflow).

## pixee workflow list

```
pixee workflow list [--repo <name-or-uuid> | --project <name-or-uuid>]
```

- `--repo` lists that repository's own workflows. The project workflows that also run on it are
  not included. To see every workflow that runs on a repository, run
  `pixee repo view <repo-uuid> --expand applicable-workflows --json`:
  `_embedded["applicable-workflows"]` lists the repository's own workflows and its project's,
  disabled ones included (check `enabled`), each with `_links.repository` or `_links.project`
  naming its owner. A repository in no project lists only its own. A server without project
  workflows offers no such link, and the error lists the links it does offer. To find a
  repository's project, run
  `pixee repo view <repo-uuid> --expand project-membership --json`: the project's UUID is the
  last path segment of `_embedded["project-membership"]._links.project.href`, and passes to
  `--project`. When the repository is in no project, that command prints nothing and exits 3, as
  it does for an unknown repository UUID. Without `--json`, the repository's fields print before
  the not-found error, which tells the two apart.
- `--project` lists the project's workflows.
- Neither flag lists every repository workflow, on every repository. Project workflows are not
  included.
- Passing both exits 1 with `Pass at most one of --repo or --project`.
- Text output is tab-separated with columns `id`, `name`, `event`, `action`, `tool`.
- Pagination is transparent — every matching workflow is emitted in one call. There is no
  `--paginate` flag here; `--paginate` only lives on `pixee api`.
- The text columns do not name the owner. In `--json`, each workflow carries `_links.project` for
  a project workflow or `_links.repository` for a repository workflow, titled with the project's
  name or the repository's full name.

## pixee workflow view

```
pixee workflow view <workflow-id>
```

Fetch a single workflow by UUID. `<workflow-id>` is the value shown in the `id` column of
`pixee workflow list`.

Default text mode prints a `Key: value` block, one field per line: `ID`, `Name`, the owner,
`Enabled`, `Tool`, `Created at`, `Event`, and `Action`. `Event` and `Action` carry their
configuration inline, e.g. `Event: schedule (cadence: daily, branch: main)`; a workflow that
follows the default branch shows no `branch` (or `target_branch`). The owner line comes right
after `Name:`: `Project: <name>` for a project workflow, or `Repository: <full name>` for a
repository workflow. A deleted workflow whose project is gone prints neither. Use `--output json`
(or `--json`) for the full HAL body, which adds the `_links` envelope and any fields the text view
omits.

- `--expand <relation>` — **repeatable**. Follow one of the workflow's `_links` and render it
  inline. The `Expand:` line names the relations on offer; `project` or `repository` renders the
  owner, and `runs` renders the workflow's run history. A project workflow's runs span its
  project's repositories, each run with its own repository.

A non-existent UUID returns the standard not-found error and exits 3.

## pixee workflow create

`pixee workflow create` does not take an `--event` flag. Event kind is selected via a subcommand:

- `pixee workflow create schedule` — cadence-based.
- `pixee workflow create new-scan` — triggered when a new scan is uploaded on a branch.
- `pixee workflow create pull-request-scan` — triggered on pull-request scans.

All three share the [shared create flags](#shared-create-flags) below; event-specific flags
differ:

**schedule** — `--cadence <daily|weekly>` (required), `--start <iso8601>` (optional start time
with timezone, e.g. `2026-05-01T00:00:00Z`), `--branch <name>` (exact branch name; omit it for
the default branch).

**new-scan** — `--branch <pattern>` (optional; supports a `*` suffix, e.g. `release/*`; omit it
for the default branch).

**pull-request-scan** — `--target-branch <pattern>`, `--source-branch <pattern>` (each optional;
supports `feature/*` style patterns; omit `--target-branch` for the default branch).

### Shared create flags

Every `create` subcommand accepts:

- `--repo <name-or-uuid>` or `--project <name-or-uuid>` — pass **exactly one**. `--repo` creates
  a repository workflow; `--project` creates a project workflow that runs on each repository in
  the project. Neither or both exits 1 with `Pass exactly one of --repo or --project`.
- `--tool <tool>` — **required**. Scanner tool (`sonar`, `semgrep`, `codeql`, etc.).
- `--action <kind>` — **required**. `create-patch` or `none`.
- `--severity-labels <csv>`, `--min-severity-score <int>`, `--max-severity-score <int>`,
  `--min-fix-confidence <high|medium|low|no-rating>`, `--finding-limit <int|none>` — optional
  severity filters. **All require `--action create-patch`**; they have no meaning for
  `--action none`.

`--severity-labels` and `--min/max-severity-score` are **mutually exclusive**: pick either
label-based or score-based filtering. The CLI rejects mixed usage at parse time (exit code 1)
before any network call.

An omitted `--branch` (or `--target-branch`) means the default branch: each repository's own for
a project workflow, which each repository resolves for itself, and the repository's for a
repository workflow.

## pixee workflow update

`pixee workflow update` is a **partial update**: only the flags you pass are changed; everything
else is left as-is on the server. Like `create`, the event kind is selected via subcommand, and
the workflow ID is a positional argument:

- `pixee workflow update schedule <workflow-id>` — for cadence-based workflows.
- `pixee workflow update new-scan <workflow-id>` — for new-scan workflows.
- `pixee workflow update pull-request-scan <workflow-id>` — for PR-scan workflows.

The subcommand must match the workflow's existing event kind; you cannot retype a `schedule`
workflow into a `new-scan` via update. There is no `--repo` or `--project` flag — the workflow
UUID disambiguates by itself, and `update` works on repository and project workflows alike. The
owner cannot change either.

Event-specific flags mirror `create`:

- **schedule** — `--cadence`, `--branch`, `--start`.
- **new-scan** — `--branch`.
- **pull-request-scan** — `--target-branch`, `--source-branch`.

### Shared update flags

Every `update` subcommand also accepts:

- `--name <name>` — rename the workflow.
- `--enabled` / `--disabled` — toggle the workflow on or off. **Mutually exclusive**; pass at
  most one.
- `--action <kind>`, `--severity-labels`, `--min-severity-score`, `--max-severity-score`,
  `--min-fix-confidence`, `--finding-limit` — same semantics and same `--action create-patch`
  requirement as on `create`. The `--severity-labels` vs `--min/max-severity-score` mutual
  exclusion still applies.
- `--unset <field>` — repeatable. **Clears** a nullable field back to `null` instead of setting
  it; use this to drop a filter rather than change it. Per-subcommand fields:
  - schedule: `start`, `branch`, `severity-labels`, `min-severity-score`, `max-severity-score`,
    `min-fix-confidence`, `finding-limit`.
  - new-scan: `branch`, `severity-labels`, `min-severity-score`, `max-severity-score`,
    `min-fix-confidence`, `finding-limit`.
  - pull-request-scan: `target-branch`, `source-branch`, `severity-labels`,
    `min-severity-score`, `max-severity-score`, `min-fix-confidence`, `finding-limit`.

  `--unset branch` makes the workflow follow the default branch: each repository's for a project
  workflow, its repository's for a repository workflow. It cannot be combined with `--branch` on
  the same call (exit 1). `--unset target-branch` does the same for a `pull-request-scan`
  workflow's target branch.

  Action-scoped fields (`severity-labels`, `min/max-severity-score`, `min-fix-confidence`,
  `finding-limit`) require `--action create-patch` on the same call, even when only unsetting.

## pixee workflow run

```
pixee workflow run <workflow-id>
```

Trigger a scheduled workflow on demand. `<workflow-id>` is the UUID shown in the `id` column of
`pixee workflow list`.

`run` targets `schedule` workflows specifically — `new-scan` and `pull-request-scan` workflows
fire on their own events (incoming scan, pull-request scan) and there is nothing for the agent
to trigger manually. Pairs naturally with `pixee workflow update schedule --enabled` for the
"re-enable, then kick off once now" flow.

On a project workflow, the server accepts the run (`202`) and starts it on each repository in the
project in the background, and the CLI prints
`Started run of workflow <id> on each repository in its project`. A repository the run skips, such
as one without the workflow's branch, gets no run. On a repository workflow it prints
`Started run of workflow <id>`. A disabled workflow cannot be run, at either level.

To follow a run, check `pixee workflow view <id> --expand runs`. In text mode the workflow's
fields, the `Expand:` line, and a blank line come first; the runs start after the `runs (N)` line,
newest first, one JSON object per line carrying its `state` and its repository in
`_links.repository`. A project workflow's runs appear as each repository's starts. The view
follows every page of the workflow's history, so for a quick look stop early with
`| head -n 30`, which shows only the newest runs. Stopping early only works in text mode: `--json`
fetches every page before it prints.

Disabling or deleting a workflow cuts short its runs that are still in progress, at either level.
A run whose analysis has not finished, or whose pull request decision has not started, ends
without opening, refreshing, or closing a fix pull request; its analysis itself still finishes. A
run already changing its pull request finishes that change. On a project workflow, disabling or
deleting also stops the rest of the fan-out: repositories the run has not reached yet get no run.
So wait for a run to finish before disabling or deleting its workflow. To check, list every run
still in progress that started at or after the time you called `run` (ISO 8601, e.g.
`2026-12-09T16:00:00Z`):
`pixee api '/api/v1/workflows/<id>/runs?state=in-progress&started-after=<iso8601>' --paginate`.
`--paginate` prints every page's runs as one JSON array, `[]` when none match. For a project
workflow an empty list is not enough: there is no signal that the fan-out has finished, and a
repository it skips gets no run. Count every run started since then, finished or not, by leaving
out `state`:
`pixee api '/api/v1/workflows/<id>/runs?started-after=<iso8601>' --paginate | jq length`. Wait
until that count stops growing and the `in-progress` list is empty, or ask the user before
cutting the fan-out short.

No flags. No `--repo` or `--project` flag — the workflow UUID disambiguates by itself.

## pixee workflow delete

```
pixee workflow delete <workflow-id>
```

`<workflow-id>` is the workflow's UUID (shown in the `id` column of `pixee workflow list`). No
`--repo` or `--project` flag — deletion targets the workflow ID directly, at either level.

Deleting a workflow does not close the fix pull requests it opened: they stay open and are no
longer refreshed.

## Replacing repository workflows with a project workflow

After creating a project workflow, retire the repository workflows it makes redundant. Do not
delete them all at once:

1. List both levels: `pixee workflow list --project <project> --json`, and
   `pixee workflow list --repo <repo-uuid> --json` for each repository in the project.
   `pixee repo list --project <project-uuid> --include-uninstalled --json` lists them all; pass
   each row's `id`, since a name does not resolve for an uninstalled repository.
2. Treat a repository workflow as replaced only when the project workflow is enabled (its
   `enabled` field is `true` in `pixee workflow list --project <project> --json`) and the
   repository workflow's tool, event, and branch (for `pull-request-scan`, both target and source
   branch) match what the project workflow matches on that repository, and its action settings are
   equivalent: action, severity labels or scores, minimum fix confidence, finding limit, and for
   `schedule` the cadence and start. A workflow that differs in any of these does something the
   project workflow does not; keep it. That includes a repository workflow that matches more
   branches than the project workflow, such as a `new-scan` on `*` beside a project workflow with
   no branch, which covers only the default branch. Both still analyze the default branch's
   scans, so tell the user about that overlap; narrowing the repository workflow's branch is
   theirs to decide. A disabled project workflow runs nowhere, so
   it replaces nothing: enable it first (`pixee workflow update <event> <id> --enabled`) or keep
   the repository workflows.
3. Confirm each deletion with the user, naming the workflow and its repository, before running
   `pixee workflow delete`.
4. Tell the user what happens to each deleted workflow's open fix pull requests: they stay open
   and are no longer refreshed, and the project workflow may open its own fix pull request beside
   each one on the same branch. The old ones are theirs to close.

## Examples

```bash
# List every workflow on a repo
pixee workflow list --repo pixee/pixee-platform

# Inspect a single workflow by UUID
pixee workflow view a1b2c3d4-5e6f-7a8b-9c0d-1e2f3a4b5c6d

# Pull the full HAL body to see the event-specific configuration
pixee workflow view a1b2c3d4-5e6f-7a8b-9c0d-1e2f3a4b5c6d --json | jq '{event, action, tool}'

# Daily scheduled scan, patching high/blocker Sonar findings on the default branch
pixee workflow create schedule \
  --cadence daily \
  --repo pixee/pixee-platform \
  --tool sonar --action create-patch --severity-labels high,blocker

# Patch every incoming scan on any release branch
pixee workflow create new-scan \
  --branch 'release/*' \
  --repo pixee/pixee-platform \
  --tool semgrep --action create-patch --min-severity-score 7

# Evaluate PR scans from feature/* into main, without creating patches
pixee workflow create pull-request-scan \
  --target-branch main --source-branch 'feature/*' \
  --repo pixee/pixee-platform \
  --tool codeql --action none

# Create a project workflow that fixes Sonar blockers on every repository's default branch
pixee workflow create new-scan \
  --project Payments \
  --tool sonar --action create-patch --severity-labels blocker

# List a project's workflows
pixee workflow list --project Payments

# Disable a workflow without changing anything else
pixee workflow update schedule a1b2c3d4-5e6f-7a8b-9c0d-1e2f3a4b5c6d --disabled

# Re-enable and rename a new-scan workflow
pixee workflow update new-scan a1b2c3d4-5e6f-7a8b-9c0d-1e2f3a4b5c6d \
  --enabled --name release-scans

# Tighten the severity floor on an existing pull-request-scan workflow
pixee workflow update pull-request-scan a1b2c3d4-5e6f-7a8b-9c0d-1e2f3a4b5c6d \
  --action create-patch --min-severity-score 8

# Drop the start time and clear the severity-labels filter on a schedule workflow
pixee workflow update schedule a1b2c3d4-5e6f-7a8b-9c0d-1e2f3a4b5c6d \
  --unset start --action create-patch --unset severity-labels

# Make a workflow follow the default branch again
pixee workflow update new-scan a1b2c3d4-5e6f-7a8b-9c0d-1e2f3a4b5c6d --unset branch

# Delete a workflow by UUID
pixee workflow delete a1b2c3d4-5e6f-7a8b-9c0d-1e2f3a4b5c6d

# Re-enable a paused schedule workflow, then trigger it once on demand
pixee workflow update schedule a1b2c3d4-5e6f-7a8b-9c0d-1e2f3a4b5c6d --enabled
pixee workflow run a1b2c3d4-5e6f-7a8b-9c0d-1e2f3a4b5c6d
```

## Best practices

- For scripts, pass `--repo` and `--project` as UUIDs — stable under rename and never ambiguous.
  Names are fine for humans when the match is unique.
- Use `--output json` (or the `--json` shorthand) when piping `workflow list` into `jq`; the
  default text output drops fields that are not in the five-column set.
- Keep severity filters to one mode (labels *or* scores); the CLI rejects mixed usage before the
  network call, but the failure still spends a CI cycle.
- `update` is partial — pass only the flags that need to change. Re-sending unchanged values
  works but adds noise to scripts and audit logs.
- To clear a nullable filter on `update`, use `--unset <field>` rather than passing an empty
  value to the regular flag (which is a parse error). Action-scoped fields still require
  `--action create-patch` on the same call when unsetting.
- `--enabled` and `--disabled` are mutually exclusive on `update`; pass at most one per call.
- The `update` subcommand must match the workflow's existing event kind. To change event kind,
  or to move a workflow between a repository and a project, delete and recreate.
- `pixee workflow run` only makes sense for `schedule` workflows; `new-scan` and
  `pull-request-scan` workflows fire on their own events. Use `run` for the "re-enable, then
  trigger once now" or "kick off the cadence ahead of schedule" patterns.
