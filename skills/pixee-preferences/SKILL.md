---
name: pixee-preferences
description: "Read and write Pixee preferences at the organization, project, and repository levels, preview the effective preferences a repository's analysis receives, and choose when short policy belongs in preferences rather than coding guidelines."
license: Apache-2.0
compatibility: Requires the pixee CLI binary on PATH
metadata:
  version: 1.0.0
  openclaw:
    category: "developer-tools"
    requires:
      bins:
        - pixee
    cliHelp: "pixee organization preferences --help"
---

# pixee preferences

> **PREREQUISITES:** Read `../pixee-shared/SKILL.md` for global flags, exit codes, and error
> handling, `../pixee-auth/SKILL.md` if authentication needs to be configured, and
> `../pixee-repo/SKILL.md` for how a repository argument resolves a name, `owner/name`, or UUID.

Preferences are Markdown documents that admins write at three levels, each at most 250,000
characters. The organization document applies to every repository, a project's document to every
repository in the project, and a repository's document to that repository. Where statements from
different levels conflict, the most specific level wins; statements from one level never override
each other, and both apply. For each repository, Pixee synthesizes one **effective preferences**
document from the levels that apply, with the reasoning model the operator configures, and only the
statements that apply reach the analysis, in their authors' words. Preferences shape both *triage*
(is a given finding a real risk here?) and *remediation* (how should the fix look in this
codebase?).

Each level is stored as one document with audit metadata (`content`, `updated_at`, `updated_by`)
and a history of saved versions. The organization level's `org_id` is hardcoded to
`default-organization`; an `--org-id` flag is planned once the platform supports multi-org.

## Levels and precedence

| Level | Command | Applies to |
| ----- | ------- | ---------- |
| Organization | `pixee organization preferences` | every repository |
| Project | `pixee project preferences <project>` | every repository in the project |
| Repository | `pixee repo preferences <repository>` | that repository |

- The most specific level wins where statements conflict: a repository statement overrides a
  conflicting project or organization statement, and a project statement overrides a conflicting
  organization statement. A project statement overridden in one repository still applies to the
  project's other repositories.
- An empty document adds no statements, so emptying a level removes it. Its history stays
  readable.
- A repository in no project gets no project level.
- Moving a repository to another project changes which project document applies to it at its next
  analysis.

`<project>` is a project name (matched case-insensitively) or UUID; an unknown project exits 3.
`<repository>` is a repository name, `owner/name`, or UUID, resolved as `pixee-repo` describes.

Older binaries lack the project and repository commands and `history`, and reject content far
shorter than 250,000 characters. On them `pixee project preferences --help` prints a parent
command's help (`pixee project`, or `pixee` on binaries without `pixee project`) instead of an
error. Run it first: its usage line must read `pixee project preferences`,
otherwise upgrade the CLI (see `pixee-shared`). Against a server that predates these levels, the
commands exit 1 naming the relation the server lacks: `Project <id> does not offer
'preferences'`, `Repository <id> does not offer '<relation>'`, or `The server offers no 'versions'
relation for organization preferences.`

Admins can also edit each level in the Pixee web app: the organization's *Settings → Preferences*
page, and the Preferences tab of a project's or a repository's details page. The CLI and the web
app write the same documents.

## pixee \<level\> preferences get

```
pixee organization preferences get [--content-only]
pixee project preferences get [--content-only] <project>
pixee repo preferences get [--content-only] <repository>
```

- Default text output: a two-line header, `Org: <id>`, `Project: <name>`, or
  `Repository: <owner/name>`, then `Updated: <iso> by <actor>` (colon separated, no tabs, because
  the markdown body is multiline and tabs are reserved for list commands), a blank line, then the
  `content` body emitted verbatim with no synthetic trailing newline.
- `--content-only` prints the body alone, byte-for-byte. Designed for piping into a file,
  `less`, `bat`, or a diff tool. No header, no trailing newline added.
- `--output json` (or `--json`) emits the full record including the HAL `_links` envelope.
  See `../pixee-api/SKILL.md` for HAL conventions; do not restate them in scripts.
- When a level has never been saved, the command exits 0 with no stdout and writes a single line
  to stderr: `no organization preferences set`, `no project preferences set`, or
  `no repository preferences set`. Branch on this for fresh-level flows.

## pixee \<level\> preferences set

```
pixee organization preferences set (--from-file <path> | --content <string>)
pixee project preferences set (--from-file <path> | --content <string>) <project>
pixee repo preferences set (--from-file <path> | --content <string>) <repository>
```

- `set` replaces the level's entire document with the given content; nothing is merged. Setting a
  single statement removes every other statement at that level. To add or change a statement,
  read the level with `get --content-only`, edit that content, then `set` the full result.
- Exactly one of `--from-file` or `--content` is required; passing both, or neither, is a
  parse error (exit 1) before any network call.
- `--from-file -` reads `content` from stdin, enabling get-transform-set pipelines.
- Content over 250,000 characters is rejected client-side before the round-trip with the
  observed character count in the error.
- Content that ends inside a code block or HTML block that is never closed is refused by the
  server with `400` (exit 1).
- Optimistic concurrency is handled internally: the CLI reads the level, then sends the save with
  `If-Match: <etag>`. Agents and scripts never touch ETag headers directly. That ETag protects
  only `set`'s own read-then-write, not an earlier `get`: in a `get | <transform> | set`
  pipeline, a save another writer makes after the `get` and before `set` reads the level is
  overwritten with no 412.
- On HTTP 412, the CLI exits 1 with a stderr line naming who saved the level since it was read,
  and when:
  `error: concurrent modification: {updated_by} saved {label} preferences at {updated_at}, after
  this command read them; re-run to refresh`, where `{label}` is `organization`, `<name> project`,
  or `<owner/name> repository`. When the server does not name the writer, the line reads
  `error: concurrent modification: another writer updated {label} preferences between read and
  write; re-run to refresh`. Detect a conflict by checking that stderr contains
  `concurrent modification:`; the line starts with the `error: ` label. A 412 means someone else
  just saved, so re-sending the same content would overwrite their save. Re-read the level with
  `get --content-only`, re-apply the change to that content (or re-author against it), then
  `set` again.
- A caller who may not edit the level exits 5 without sending the save (see [Access](#access)).
- On success, output mirrors `get` (default header + body in text mode, full record in JSON
  mode).

## pixee \<level\> preferences history

```
pixee organization preferences history [--version-number <n>]
pixee project preferences history [--version-number <n>] <project>
pixee repo preferences history [--version-number <n>] <repository>
```

- Lists the level's saved versions, newest first; pagination is followed transparently. Text
  output columns (tab-separated): `number`, `created_by`, `created_at`.
- `--version-number <n>` prints that version instead: a `Version: <n>` /
  `Created: <iso> by <actor>` header, a blank line, then the version's content verbatim. A number
  no version has exits 3; a value that is not a positive integer exits 1 before any request.
- `--output json` emits the versions as an array, or with `--version-number`, that version's
  record. Each version carries `conflict_check` (see [Checking the result](#checking-the-result)).

```
2	kchen@pixee.ai	2026-11-24T15:40:52.006Z
1	kchen@pixee.ai	2026-11-19T12:14:36.442Z
```

## pixee repo preferences preview

```
pixee repo preferences preview <repository>
```

Shows the effective preferences the repository's next analysis receives. The header gives the
generation's `Status:` (`ready`, `generating`, or `failed`) and `Up to date: yes|no`; `no` means
the generation's inputs have changed since it was built: a level's version, the repository's
project, or the synthesis model or version Pixee uses.

- **Ready:** `Built from:` names each level's version and author, and `Combined by:` the synthesis
  model, or `Used unchanged:` when only one level is non-empty. Then every statement, each headed
  `[<id>] <level>`, where `<id>` is the level and position (`project-1`). An overridden statement
  is marked `(overridden)` and followed by the statement that overrode it and the reason:

  ```
  Status:     ready
  Up to date: yes
  Built from: organization v7 by asmith@pixee.ai; project Pixee ADO v4 by jdoe@pixee.ai; repository v2 by kchen@pixee.ai
  Combined by: gpt-5.4-mini (synthesis version 1)

  [organization-1] organization
  Use parameterized queries for all SQL.

  [project-1] project Pixee ADO (overridden)
  Always prefer the ESAPI library to mitigate path traversal.
    overridden by repository-1: The repository says ESAPI does not work there and names FooBar for the same purpose.

  [repository-1] repository
  ESAPI is not compatible with this repository; use our internal FooBar library to mitigate path traversal.
  ```

  The analysis receives only the statements not marked overridden, without the labels.
- **Generating:** `Phase:`, `Requested:`, and once it starts, `Started:`.
- **Failed:** `Cause:`, `Detail:`, and `Levels:` with each level's version and size. When an
  earlier generation was ready, the preview prints it after `Analyses use the last ready
  generation:`, because analyses keep using it. A failed preview still exits 0.
- A repository with no generation yet prints only its `Up to date:` line and `No effective
  preferences have been generated for this repository yet.`; one with no non-empty level prints `No
  preferences apply to this repository.`
- `--output json` emits the preview as the server returned it, with the shown generation under
  `_embedded.generation` and, when that one is not ready, the generation analyses still use under
  `_embedded["ready-generation"]`.

## pixee repo preferences regenerate

```
pixee repo preferences regenerate <repository>
```

- Starts a generation of the repository's effective preferences from the levels' current
  versions, and waits for it: the CLI writes `Regenerating effective preferences…` to stderr and
  polls every 5 seconds. A generation decided without a model (at most one non-empty level, a level
  ending in an unclosed block, or no model configured) finishes at once.
- On success, prints the generation as `preview` does, without the `Up to date:` line; `--json`
  prints the generation record.
- When the generation fails, it prints `Status: failed` with `Cause:`, `Detail:`, and `Levels:`,
  then exits 1 with `effective preferences could not be generated: <cause>: <detail>` on stderr.
- Interrupting with Ctrl-C stops the wait, not the generation.
- A caller who may not regenerate exits 5 without starting one (see [Access](#access)).

## Access

Only admins edit preferences when role enforcement is on: signed-in admins, service accounts in
the admin group, and the deployment's shared API key, which the operator sets and which holds
admin. The same holds for `regenerate`. A `set` or `regenerate` without permission exits 5, with
`You can't edit <label> preferences: the server offers no replace template for this caller.` or
`You can't regenerate these preferences: the server offers no create template for this caller.`
Anyone signed in can `get`, `history`, and `preview`.

## Writing statements

A **statement** is one top-level block of a level's Markdown: a paragraph, a list item together
with its nested items, a heading, a code block, a table, a block quote, an HTML block, or a
thematic break (`---`). A statement is what applies or is overridden, and a statement that only
partly conflicts with a more specific level is overridden as a whole. So:

- Write a series of cohesive statements: one decision per paragraph or top-level list item.
- Split a long paragraph that mixes rules, so an override at a more specific level removes only
  the rule it conflicts with.
- Headings and thematic breaks give context and are never overridden.
- Never end a level inside a code block or HTML block that is not closed: the save is refused with
  `400`.

## Checking the result

After a save, run `pixee repo preferences preview <repository>` on an affected repository to see
which statements apply, which were overridden, and why. When it reports `Up to date: no`, the
shown generation was built from earlier inputs: `pixee repo preferences regenerate <repository>`
builds it now (admins only), and otherwise the repository's next analysis regenerates it.

A save of a level is also checked for statements that conflict within that level. The check runs
after the save returns. The product's editor shows the conflicting pairs; in the CLI,
`history --json` gives each version's `conflict_check.status` (`pending`, `completed`, `not-run`,
or `not-needed`) and, once completed, `conflict_check.conflict_count`;
`history --version-number <n> --json` adds `conflict_check.conflicts`, each pair of statements
with the reason they conflict. Both statements of a pair still apply, so reword one to resolve it.

## Preferences or coding guidelines?

Pixee accepts two kinds of organization guidance, and they are not interchangeable. Preferences
are policy Pixee applies on every analysis: Pixee considers every statement that applies for each
finding. Coding-guidelines documents (see `../pixee-coding-guidelines/SKILL.md`) are reference
material: Pixee keeps the uploaded documents intact and consults matching passages when triaging
and fixing SAST findings.

Put guidance in **preferences** when it is:

- A decision about how Pixee behaves: which rules or vulnerability classes are in scope, rules to
  disable or mark remediable, paths to ignore. Only preferences configure these
  deterministically.
- A short choice a human has reviewed, such as "fix SQL injection with our `JooqDao`
  helper" or "services behind the internal mesh are not internet-reachable".
- Guidance that must also reach SCA analysis, which does not consult coding guidelines.

Guidance that applies to one application belongs in that project's preferences, and guidance that
applies to one repository in that repository's.

Upload **coding guidelines** when the source is:

- A long, formal document (a secure coding standard, an architecture handbook, a wiki export).
- Owned by another team and revised on its own schedule; uploading the new revision and deleting
  the superseded one keeps Pixee current without re-deriving anything.
- Something findings should be traceable to; retrieved passages stay labeled with their source
  document.

Uploads go through the Pixee web app or the API; the CLI only lists coding-guidelines documents.

When an organization has formal standards, use both: upload the documents as written, and keep
preferences for the handful of always-on decisions. Don't condense a long standard into
preferences to fit the 250,000-character limit. The summary drops detail the agent judged
unimportant and goes stale when the standard changes, while uploaded guidelines stay as written.

Because guidelines are matched against passages rather than read in full, a preference is the more
dependable choice for a rule that must apply to every relevant finding. Promote a critical rule
from a guidelines document into preferences rather than relying on retrieval alone, and keep the
two in sync when the standard changes.

## Writing effective preferences

Preferences come in three flavors:

- **Remediation guidance.** How the team prefers to fix specific vulnerability classes:
  preferred libraries, internal utility classes, code patterns to use or avoid.
- **Triage context.** Why a finding may not be a real risk here: deployment architecture,
  compensating controls (WAF, network isolation, MFA), intentional patterns, false-positive
  zones.
- **Rule preferences.** Enable or disable specific scanner rules by tool name and rule ID,
  including marking rules as remediable when Pixee should attempt an automatic fix.

For worked examples of each flavor, and of one level overriding another, see
[`references/preferences-authoring.md`](references/preferences-authoring.md). Treat those examples
as starting points and adapt them to the org's stack, tone, and compliance posture.

## Examples

```bash
# Print the body verbatim, suitable for piping into an editor or less
pixee organization preferences get --content-only

# Pretty-print the record as JSON, then pull a single field with jq
pixee organization preferences get --json | jq -r '.updated_by'

# Fetch the level's canonical resource through its HAL self link (do not hardcode the path)
href=$(pixee organization preferences get --json | jq -r '._links.self.href')
pixee api "$href"

# Replace the whole level with a document authored offline
pixee organization preferences set --from-file ./pixee-preferences.md

# Replace the whole level inline from a heredoc
pixee organization preferences set --content "$(cat <<'EOF'
# Risk Guidance

## SQL Injection
Prefer Spring NamedParameterJdbcTemplate with :namedParameters.
EOF
)"

# Apply an edit command to the latest content and save the result. On a concurrent-modification
# conflict, re-read and re-apply the edit instead of overwriting the save that caused the 412; fail
# on anything else. A save landing between the `get` and `set`'s own read is still overwritten.
edit_org_preferences() {
  local doc err; doc=$(mktemp); err=$(mktemp)
  for attempt in 1 2 3; do
    pixee organization preferences get --content-only >"$doc" || break
    "$@" <"$doc" >"$doc.edited" || break
    if pixee organization preferences set --from-file "$doc.edited" 2>"$err"; then
      rm -f "$doc" "$doc.edited" "$err"; return 0
    fi
    grep -q 'concurrent modification:' "$err" || break
  done
  cat "$err" >&2; rm -f "$doc" "$doc.edited" "$err"; return 1
}
edit_org_preferences sed 's/old-vendor/new-vendor/g'

# Replace a project's preferences, which apply to every repository in the project
pixee project preferences set "Payments" --from-file ./payments-preferences.md

# Add a statement to one repository's own preferences: read the level, append, save the full
# result. Chain the steps so a failed read stops the flow instead of saving only the new statement
pixee repo preferences get --content-only pixee/pixee-platform >./repo-preferences.md \
  && printf '\n\n%s\n' "ESAPI is not compatible with this repository; use our internal FooBar library to mitigate path traversal." \
    >>./repo-preferences.md \
  && pixee repo preferences set pixee/pixee-platform --from-file ./repo-preferences.md

# List a repository's saved versions, then print version 1
pixee repo preferences history pixee/pixee-platform
pixee repo preferences history pixee/pixee-platform --version-number 1

# See which statements reach the repository's analysis, and which were overridden and why
pixee repo preferences preview pixee/pixee-platform

# List the ids of the statements that were overridden
pixee repo preferences preview pixee/pixee-platform --json \
  | jq -r '._embedded.generation.statements[]? | select(.overridden_by | length > 0) | .id'

# Rebuild the effective preferences now instead of at the next analysis (admins only)
pixee repo preferences regenerate pixee/pixee-platform
```

## Best practices

- Author non-trivial preferences as a file (typically `pixee-preferences.md` in a repo root
  or an internal docs repo) and push with `--from-file`. Reserve `--content` for one-liners
  and shell heredocs that are meant to replace the whole level, such as a first save to an empty
  one. Pushing a file replaces the level, including any edit made since in the web app, so unless
  that file is the level's only source, start from `get --content-only` and carry over such edits.
- Use `--content-only` when piping into editors, diffs, or `less`. Use `--output json` for
  programmatic inspection and HAL traversal.
- Put each rule at the least specific level it holds for: organization-wide rules in the
  organization document, an application's rules in its project's, and one repository's
  exceptions in that repository's. Use project and repository UUIDs in scripts; names can change.
- After saving a level, `preview` an affected repository to confirm the statements that apply are
  the ones intended.
- When composing preferences with help from external context (Notion pages, internal wikis,
  MCP-connected knowledge bases), extract only the behavioral decisions described in
  [Preferences or coding guidelines?](#preferences-or-coding-guidelines); recommend uploading
  long-form standards as coding guidelines instead of summarizing them. Draft the candidate
  document from the level's current content (`get --content-only`), keeping that content as the
  baseline, and route it through a human owner if the agent does not have authority to set policy
  at that level. Once approved, re-read the level and diff it against the baseline: any difference
  is another writer's save, so carry it into the draft, then push the full result via
  `--from-file`.
- Treat HTTP 412 as expected when multiple agents or humans edit concurrently. It means someone
  saved the level after `set` read it, and the message names who. Never re-send the same content:
  re-read with `get --content-only`, re-apply the change (or re-author against the latest
  content), then `set`. Don't retry other failures: an unclosed block (`400`) or a missing
  permission (exit 5) fails the same way every time.
