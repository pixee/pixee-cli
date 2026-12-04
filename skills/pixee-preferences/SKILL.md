---
name: pixee-preferences
description: "Read and write Pixee preferences at the organization, project, and repository levels, preview the effective preferences a repository's analysis receives, and choose when short policy belongs in preferences rather than coding guidelines."
license: Apache-2.0
compatibility: Requires the pixee CLI and jq binaries on PATH
metadata:
  version: 1.0.0
  openclaw:
    category: "developer-tools"
    requires:
      bins:
        - pixee
        - jq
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

Binaries that have these commands but predate `set --if-match` print no `--if-match` line in
`pixee organization preferences set --help`; upgrade the CLI before editing a level as
[Editing a level](#editing-a-level) describes.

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
- `--output json` (or `--json`) emits the full record including the HAL `_links` envelope and
  `etag`, the level's version as `set --if-match` takes it, double quotes included (`jq -r .etag`
  keeps them). See `../pixee-api/SKILL.md` for HAL conventions; do not restate them in scripts.
- When a level has never been saved, text mode and `--content-only` exit 0 with no stdout and
  write a single line to stderr: `no organization preferences set`, `no project preferences set`,
  or `no repository preferences set`. `--json` prints the level without `content`, `version`,
  `updated_at`, or `updated_by`, but with its `etag`, so the first save is guarded like any other.
  Branch on this for fresh-level flows. A server from before ISS-9320 "Advertise a HAL-FORMS
  Template on Organization Preferences" answers a never-saved organization level with `204` and
  no body, so `--json` prints nothing there either and there is no `etag`: make the first save a
  plain `set`. It guards only its own read and write, sending `If-None-Match: *` while the level is
  still unsaved, so a save made between the `get` and the `set` is overwritten.

## pixee \<level\> preferences set

```
pixee organization preferences set (--from-file <path> | --content <string>) [--if-match <etag>]
pixee project preferences set (--from-file <path> | --content <string>) [--if-match <etag>] <project>
pixee repo preferences set (--from-file <path> | --content <string>) [--if-match <etag>] <repository>
```

- `set` replaces the level's entire document with the given content; nothing is merged. Setting a
  single statement removes every other statement at that level. To add or change a statement,
  edit the level as [Editing a level](#editing-a-level) describes.
- Exactly one of `--from-file` or `--content` is required; passing both, or neither, is a
  parse error (exit 1) before any network call.
- `--from-file -` reads `content` from stdin.
- Content over 250,000 characters is rejected client-side before the round-trip with the
  observed character count in the error.
- Content that ends inside a code block or HTML block that is never closed is refused by the
  server with `400` (exit 1).
- `--if-match <etag>` saves only if the level is still the version `etag` names: pass the `etag`
  of the `get --json` the new content was written from. The CLI sends it as `If-Match` without
  reading the level itself, so a save anyone made since that `get` answers 412 and nothing is
  written. The value must be the `etag` as printed, double quotes included, and from a `get` of the
  same level by the same caller; anything not shaped like an `etag` exits 1 before any request.
- Without `--if-match`, `set` reads the level and sends that read's ETag, which guards only `set`'s
  own read-then-write. Use it only to replace a level outright, with content written without
  regard to what the level held.
- On HTTP 412, the CLI exits 1 with a stderr line, where `{label}` is `organization`,
  `<name> project`, or `<owner/name> repository`:
  - with `--if-match`: `error: concurrent modification: {label} preferences no longer match the
    --if-match ETag; {updated_by} saved them last, at {updated_at}; get them again and redo the
    edit`. The `; {updated_by} saved them last, at {updated_at}` part is absent when the server
    does not name the writer, such as when the level has still never been saved.
  - without it: `error: concurrent modification: {updated_by} saved {label} preferences at
    {updated_at}, after this command read them; re-run to refresh`, or, when the server does not
    name the writer, `error: concurrent modification: another writer updated {label} preferences
    between read and write; re-run to refresh`.

  Detect a conflict by checking that stderr contains `concurrent modification:`; the line starts
  with the `error: ` label. A 412 almost always means someone else saved. Run `get --json` again,
  re-apply the change to its `content` (or re-author against it), then `set --if-match` its new
  `etag`. Re-sending the same content without `--if-match` would overwrite their save, and the
  same `--if-match` fails again.
- A caller who may not edit the level exits 5 (see [Access](#access)): without `--if-match`
  before sending the save, with it when the server refuses the save.
- On success, output mirrors `get` (default header + body in text mode, full record in JSON
  mode), except that `set` prints no `etag`, so the next edit starts from a new `get --json`.

## Editing a level

Edit a level as one read, then one guarded save:

1. `pixee <level> preferences get --json`, keeping its `content` (absent on a never-saved level)
   and its `etag`. Extract the content with `jq -j '.content // ""'`, which writes it
   byte-for-byte; `jq -r` appends a newline.
2. Edit that content, however long it takes: by a script, by an agent, or by a person in an editor.
3. `pixee <level> preferences set --from-file <edited> --if-match <etag>`. The double quotes are
   part of the `etag`, and the shell strips bare ones, so quote a value typed by hand:
   `--if-match '"dac4fbfb…"'`. A variable needs only its own quotes: `--if-match "$etag"`.
4. On a concurrent-modification error, start again from step 1 with the other writer's save.

`--if-match` makes the 412 cover the whole edit: a save made by anyone after step 1, in the web
app or the CLI, fails step 3 and writes nothing, instead of being overwritten.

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
`set --if-match` does not read the level first, so it exits 5 with the server's refusal instead.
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

# Apply an edit command to the level and save the result only if nobody saved since the read. On a
# concurrent-modification conflict, re-read and re-apply the edit instead of overwriting the save
# that caused the 412; fail on anything else. A server from before ISS-9320 prints no etag for a
# never-saved organization level, so that first save falls back to a plain `set`, which guards only
# its own read and write: a save made between the `get` and the `set` is overwritten.
edit_org_preferences() {
  local level doc err etag; level=$(mktemp); doc=$(mktemp); err=$(mktemp)
  for attempt in 1 2 3; do
    pixee organization preferences get --json >"$level" || break
    jq -j '.content // ""' "$level" >"$doc" || break
    etag=$(jq -r '.etag // empty' "$level") || break
    "$@" <"$doc" >"$doc.edited" || break
    if [ -n "$etag" ]; then
      pixee organization preferences set --from-file "$doc.edited" --if-match "$etag" 2>"$err"
    else
      pixee organization preferences set --from-file "$doc.edited" 2>"$err"
    fi && { rm -f "$level" "$doc" "$doc.edited" "$err"; return 0; }
    grep -q 'concurrent modification:' "$err" || break
  done
  cat "$err" >&2; rm -f "$level" "$doc" "$doc.edited" "$err"; return 1
}
edit_org_preferences sed 's/old-vendor/new-vendor/g'

# Replace a project's preferences outright, which apply to every repository in the project
pixee project preferences set "Payments" --from-file ./payments-preferences.md

# Add a statement to one repository's own preferences: read the level, append, and save the full
# result guarded by the read's etag. Chain the steps so a failed read stops the flow instead of
# saving only the new statement
pixee repo preferences get --json pixee/pixee-platform >./repo-level.json \
  && jq -j '.content // ""' ./repo-level.json >./repo-preferences.md \
  && printf '\n\n%s\n' "ESAPI is not compatible with this repository; use our internal FooBar library to mitigate path traversal." \
    >>./repo-preferences.md \
  && pixee repo preferences set pixee/pixee-platform --from-file ./repo-preferences.md \
    --if-match "$(jq -r .etag ./repo-level.json)"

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
  that file is the level's only source, edit the level as [Editing a level](#editing-a-level)
  describes and carry over such edits.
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
  document from the level's current `content` (`get --json`), keeping that content as the
  baseline, and route it through a human owner if the agent does not have authority to set policy
  at that level. An `etag` holds only for the caller that read it, so whoever saves takes their
  own: once approved, the saver runs `get --json`, diffs its `content` against the baseline and
  carries any difference (another writer's save) into the draft, then pushes the full result via
  `--from-file` with `--if-match` that read's `etag`.
- Treat HTTP 412 as expected when multiple agents or humans edit concurrently. It almost always
  means someone saved the level after the read the save was based on, and the message names who
  saved last; otherwise the `etag` came from another caller, or from before the caller's role
  changed. Never re-send the same content: re-read with `get --json`, re-apply the change (or
  re-author against the latest content), then `set --if-match` the new `etag`. Don't retry other
  failures: an unclosed block (`400`) or a missing permission (exit 5) fails the same way every
  time.
