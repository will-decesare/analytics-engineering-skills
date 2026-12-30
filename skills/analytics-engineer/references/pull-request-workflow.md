# Pull Request Workflow

## Contents

- [Establish authority and repository rules](#establish-authority-and-repository-rules)
- [Maintain the original PR description](#maintain-the-original-pr-description)
- [Gather evidence](#gather-evidence)
- [Establish the motivation](#establish-the-motivation)
- [Keep merge tasks actionable](#keep-merge-tasks-actionable)
- [Populate the PR description](#populate-the-pr-description)
- [Write the validation section](#write-the-validation-section)
- [Draft or create the PR](#draft-or-create-the-pr)
- [Verify and maintain the PR](#verify-and-maintain-the-pr)
- [Monitor dbt CI](#monitor-dbt-ci)

## Establish authority and repository rules

- Treat committing, pushing, updating a PR description, commenting, creating a
  PR, marking it ready, and merging as separate external actions. Perform only
  the actions the user authorized.
- Read repository instruction files, the PR template, contribution guidance,
  CI workflows, deployment workflow, and task-management conventions.
- Use the configured base branch. If none is documented, default to the
  repository's default branch.
- Before creating a new branch from a production base, complete the
  [remote-main preflight](dbt-workflow.md#start-from-current-remote-main).
  Fetch and verify the starting tip before branching, not only at PR creation.
  Do not refresh or rewrite an already-tested feature branch automatically.
- Follow local branch naming. If no convention exists, use a concise
  `feat/`, `fix/`, or `refactor/` name that matches the change type.
- Link the issue, task, specification or relevant dependency PR when needed.
  Omit unrelated earlier PR versions and development-history references.

## Maintain the original PR description

The original PR description is the single reviewer-facing summary. Put the
following there, including results obtained after the PR was opened:

- motivation and scope;
- model grain and contract changes;
- implementation approach;
- development-versus-production validation;
- migration, full-refresh, removal, or downstream BI impact;
- work required before or after merge.

Update the existing validation section for retests, new evidence, changed
row-level results, reporting-impact findings, and authorized deployment checks.
Do not post or refresh separate "Validation update" comments, append a running
update log, or duplicate the same summary in comments. A comment is an
exception only when the user explicitly requests one; a request to validate,
finish, or update the PR does not imply a request for a comment.

Before editing, read the current PR description. Merge the new summary into
the relevant sections, replacing superseded results without erasing material
limitations. Preserve unrelated prose, reviewer edits, template headings,
links, and checklists. Re-read before saving if the body may have changed
since it was fetched, then read back to verify the update. Do not overwrite a
live description with a stale local draft.

If editing is unavailable or unauthorized, report the blocker and provide the
proposed description text; do not substitute a comment. Leave existing
discussion comments untouched unless their editing or removal was requested.

Publish the final change and demonstrated production impact, not the conversation
that produced it. Remove superseded results, abandoned metric alternatives,
prior-iteration comparisons presented as outcomes, and implementation-history
inventories from PR text, commit messages, repository docs and comments. Keep
actual compatibility constraints, verified non-changes, accepted exceptions and
validation limits. A necessary production baseline or source cutoff remains
part of the evidence, not an excuse to publish an iteration log.

Governed metric names and recipes remain authoritative unless explicitly
changed. Recheck affected sample queries, reference values, periods, filters and
verification dates; do not promote a validation-only field into a reporting
source of truth. Mark partially refreshed reference tables by measured scope.

## Gather evidence

Before drafting or updating the description:

1. inspect the full branch diff against the intended base branch;
2. verify that the branch represents one logical piece of work;
3. list changed models, metadata, tests, macros, docs, and downstream contracts;
4. identify the grain and stable key of every changed output;
5. collect separate parse, compile, run, and test outcomes, their exact scopes,
   and meaningful failures, warnings, or skips; keep exact commands internally;
6. collect row-level development-versus-production results, including the
   isolated development schema, model/changed-column allowlist, relation names,
   difference classes based on those columns, and representative keys;
7. collect schema and value evidence for the recorded mode's selected columns.
   Include downstream model/column results only if that validation was
   explicitly requested; otherwise mark it not requested and not performed;
8. identify differences, their demonstrated causes, and acceptance sources
   under [full-validation.md](full-validation.md#accept-or-escalate-differences);
9. for dependency changes, capture actual before/after dbt Docs DAG images
   under [dag-screenshots.md](dag-screenshots.md), with durable image links;
10. identify unresolved release dependencies and exceptional post-merge work,
    such as necessary migrations or backfills. Routine verification and smoke
    testing do not belong in the PR to-do list.

For reporting deprecations, also collect the live API content-impact result
from [reporting-impact.md](reporting-impact.md): affected assets, coverage,
limitations, and agreed migration/retirement actions. This required check is
separate from optional downstream data comparisons.

Keep detailed evidence in the internal developer/tester packets. Gathering
commands, artifact paths, and fingerprints is not an instruction to publish
them. Never paste secrets, credentials, or private customer data.

Treat full validation as complete checks within the recorded mode and column
scope. Out-of-scope columns and unrequested downstream checks are intentionally
excluded, not incomplete testing, pre-merge tasks or blockers. Keep any
downstream impact notes separate from claims of executed validation. Do not
classify a required reporting-deprecation API check as unrequested or optional.

For reviewer-facing text, lead with outcomes and actionable limitations. Omit
command transcripts, raw JSON, artifact-file inventories, local paths, commit
and base SHAs, diff hashes, file/content-hash equivalence, and pre-staging
fingerprint narration. Continue verifying code state internally; omit the
verification machinery, not the actual checks. Do not hide those dumps in
collapsible sections. Add technical detail only when explicitly requested or
specifically required by the repository template, and then only what is needed.

## Establish the motivation

Description and Motivation must state both what changes and why the change is
needed. A restatement of moved fields, joins, or preserved behavior is not a
motivation. Use the work ticket or an explicit user explanation; cite the task
and include a concrete rationale sentence in the opening section.

If neither source provides the reason, have the coordinator ask the user early
(ask directly in a standalone invocation). Continue independent preparation
while waiting, but do not invent a business benefit, claim unmeasured savings,
or publish a completed description with motivation missing. Once the user
supplies a rationale, carry it through the handoffs without asking again.

For example, when the user gives the rationale for moving customer attributes,
explain that customer-grain ownership reduces repeated calculation and makes
first-order identifiers easier to understand than placing them at order grain.
Do not reuse that rationale for unrelated work without a supporting source.

## Keep merge tasks actionable

Pre-merge tasks should contain only unresolved release dependencies that need
coordination, such as ordering a dbt release and a companion BI change. For the
customer-field migration example, keep "Coordinate release sequencing" and
explain which side needs the new columns before the old columns disappear.
Do not add routine review, completed validation, generic verification, or
duplicated validation checklists. A real validation blocker remains visible
in Validation of models and must be resolved before a passing handoff; removing
it from the to-do list never waives that requirement.

Post-merge tasks should identify exceptional actions such as a specific
backfill, migration, or required cleanup. Routine smoke testing and normal
production verification are expected operational work and stay unwritten in
this section. Preserve mandatory template headings; leave the section empty
or use "None" when required and no exceptional work remains. Operational work
still follows existing environment permissions and scope.

## Populate the PR description

Use the repository's template as the authoritative structure. Keep its required
headings, remove only sections explicitly marked optional, and mark checklist
items complete only when they are true. A portable analytics PR body commonly
contains:

```markdown
## Description and Motivation

<What changed, followed by a concrete motivation from the ticket/user, and
links to tasks or related PRs.>

## To-do before merge

- [ ] <Only unresolved release coordination; omit if empty and optional.>

## Screenshots

<Real dbt Docs DAG screenshots in separate Before and After dropdowns.>

## Validation of models

<Start with parse/compile/run/test summaries and actual model scope.>

<Changed-column comparison table, followed by material key-metric differences
with reasons and acceptance status. Use the format below.>

<Required reporting-impact findings and unresolved limitations, if any.>

## Changes to existing models

<Grain, columns, semantic contracts, BI changes, compatibility, and any
full-refresh or removal instructions.>

## To-do after merge

- [ ] <Exceptional backfill, migration, or required cleanup only.>

## Checklist

- [ ] The PR is one logical piece of work.
- [ ] Models are materialized appropriately.
- [ ] New models and columns have appropriate tests and documentation.
- [ ] Unique keys or unique column combinations test the declared grain.
```

Use a descriptive title that summarizes the analytics behavior change. State
whether results, grain, schema, history, or downstream contracts change. Do not
describe an intended result as validated unless the cited check actually ran.

## Write the validation section

Keep prose concise without a rigid word or table limit. Use this order:

1. **dbt execution:** quick separate parse, compile, run, and test summaries.
   Identify changed models and, only when explicitly requested, immediate
   downstream candidates. Report failures, skips, and warnings honestly. Say
   all scoped models compiled/ran/tested without failures only when evidence
   supports each claim. Parsing may be project-wide; report its actual scope.
2. **Changed columns and causes:** summarize matches, then explain material
   production-to-development differences using the cause-based table below.
   Follow [full-validation.md](full-validation.md#explain-differences-by-cause)
   for impact units, category totals, verified examples, and acceptance evidence.
   Name the affected columns in the comparison scope or row descriptions;
   group them only when their causes and results agree. Use production as the
   baseline, not an earlier development iteration. For negligible accepted
   metric drift, exact deltas may stay internal; state the demonstrated reason.
3. **Large key-metric differences:** show production, development, the change,
   the cause, and acceptance status in a table. Preserve significant numbers
   even when accepted. Ask the user if acceptance is uncertain; logic-driven
   metric changes require explicit user acceptance for that behavior/scope.
4. **Reporting impact and limitations:** include required live impact findings
   and actionable unresolved issues. Do not repeat them in generic to-do lists.

Update the repository template's existing validation section; add one only if
it is absent. Use this as a starting point, not a separate comment or mandatory
checklist:

```markdown
## Validation of models

**dbt checks:** Parse: <result>. Compile: <result and scope>.
Run: <result and scope>. Test: <result, scope, failures/warnings/skips>.

**Comparison scope:** <mode, selected columns, baseline, population/window and key>.

| Change | Description | Accepted? | Impact (<unit>) | Example <record key> | Example <related entity key> |
| --- | --- | --- | ---: | --- | --- |
| <demonstrated cause> | <selected output in production → development> | <status; why and acceptance source> | <measured impact> | <verified ID> | <paired parent/entity ID> |
| <insufficient evidence> | <association becomes null> | <accepted as unresolved, or pending; remaining limitation> | <measured impact> | <verified ID> | <paired parent/entity ID> |

<Include the following only for material key-metric differences.>

| Metric | Production | Development | Change | Reason and acceptance |
| --- | ---: | ---: | ---: | --- |
| <metric> | <value> | <value> | <absolute/relative delta> | <cause; user acceptance or pending decision> |

**Result:** <Pass / Fail / Blocked for the actual scope>.
<Required live reporting impact, asset links, coverage limits, and unresolved
decisions when applicable.>
```

For a multi-model reporting refactor, a compact model summary can combine the
material metrics, reasons and verified non-changes. Use actual model names and
this default shape, adapting the coverage label to the requested deliverable:

| Model | Production → development difference, with reason | Validation coverage and limitations |
| --- | --- | --- |
| <model> | <production → development values and demonstrated cause> | <rows/columns assessed, verified non-changes, method/cutoff and unresolved issues> |

Explain each material accepted change in a short sentence. Include real grouping
keys and old/new row values when totals obscure reporting changes. Detailed cause
tables can supplement this when needed; do not repeat the same results in several
tables or force a fixed layout over a user-specified table.

Adapt `Impact (<unit>)` to the validated question: affected rows, distinct
customers/users/orders, or a defined measure delta. Label `count(distinct ... )`
explicitly when used. Omit the related-entity column when it is not meaningful;
otherwise include both the example record key and its associated business key.
Do not add a total across different units or overlapping distinct-entity counts.
Retain significant production/development metric values in the optional metric
table, rather than substituting only a count of affected records.

Do not fill this structure with not-applicable rows or invented results. An
empty changed-column allowlist may have no data-comparison table but still
requires reporting impact checks when dependencies are retired. Where useful,
include a single short scope note that downstream data tests were not requested.

Summarize selected-column differences and expected behavior; do not present
matching aggregates as column parity or a subset comparison as whole-row
parity. Use the same comparison scope on both sides. Publish representative,
safe record and related-entity IDs in the cause table; keep exhaustive per-row
inventories, extra samples, raw results, and commands in internal evidence.
A durable, access-controlled evidence link is optional if useful and already available;
do not substitute a list of local JSON files or create a new upload for it.

For example, a retirement with only local checks complete should say that
local checks passed but live reporting impact is still blocked. It must not
say "no pre-PR validation remains" or imply a full pass while saved-content
impact is unknown. A generic "validation complete" request does not warrant
publishing cryptographic/code-provenance details.

## Draft or create the PR

If the ticket/branch already has a PR, update that original PR's description
under the authorized scope; do not create a duplicate PR or a validation
comment. The creation steps below apply only when a new PR is needed.

1. Confirm the current branch, intended base branch, clean staging state, and
   complete diff.
2. Confirm commits are present and related. Do not create or rewrite commits
   unless the user requested that work.
3. Push the branch only with authorization.
4. Write the completed PR body to a temporary file to preserve Markdown and
   avoid shell-escaping errors.
5. Create a draft PR after a current tester `PASS`; draft status does not waive
   that gate. If motivation or screenshots remain unresolved, identify the
   incomplete preparation and do not report the PR as ready for review. Keep
   the PR draft while review or release coordination remains. Create a ready
   PR only when the repository checklist is satisfied and the user requested
   or clearly authorized a ready PR.
6. With GitHub CLI, prefer:

   ```text
   gh pr create --draft --base <base> --head <branch> \
       --title "<descriptive title>" --body-file <body-file>
   ```

   Remove `--draft` only for an authorized ready PR. Use the repository's
   purpose-built connector instead when it is the established workflow.

## Verify and maintain the PR

- Read the created PR back and verify its title, base, head, draft state, links,
  Markdown rendering, and checklist.
- If the work used an isolated development schema, include the exact task-owned
  schema names and retention considerations in the Deployer Completion Packet.
  After the PR is verified, honor any existing retention decision; ask about
  the exact schemas only if unanswered. Never delete them without authorization,
  and re-check active use before cleanup.
- Return check links and status to the coordinator for [CI monitoring](#monitor-dbt-ci).
- Update the original description's relevant sections when validation results,
  scope, migration instructions, or reporting impact change. Keep one current
  validation summary, not a series of appended updates. Do not post a separate
  comment unless the user explicitly requested it.
- After merge, follow the documented deployment workflow and complete the
  production row-level validation and to-do list. Do not deploy or mutate
  production merely because the PR merged.

## Monitor dbt CI

The analytics-engineer coordinator owns follow-through. When a PR is ready for
review and its CI check triggers, match the run to the repository, PR, tested
head or verified merge revision, dbt account, project, environment and job.
Use the PR check link and the configured dbt MCP server. A manually triggered
run may not update the PR check. Verify which check it serves.

Poll active runs at reasonable intervals until they finish. Follow replacement
attempts and discard results for a superseded head. A pass closes the loop
without a PR update or another run. A canceled or missing run, or a missing
connection, is a blocker to report. If the configured dbt tool returns an
authentication error, give the user the connection name and resume the same run
after reauthentication. If the tool itself is unavailable, distinguish that
from expired credentials. Respect repository tool-selection rules.

### Diagnose failed checks

Send the revision, run and permitted scope to an independent analytics-tester.
Use dbt MCP to read the command, failed step, logs, `run_results.json` and the
manifest or compiled SQL for the actual test step. Trace skipped checks to
their first error. If the artifacts are unavailable, use authorized warehouse
query history tied to the exact run ID and read-only replays of the same SQL.
A successful SQL query can still return rows that fail a dbt assertion.

For each failure, identify the assertion, failed keys and counts, and physical
relation on each side. Check CI selectors, clone and deferral resolution,
source freshness, date windows, and whether the analysis compares a rebuilt
CI model with a persisted production downstream model. Compare with the same
check in production. Where production parity alone is inconclusive, replay
the test on the base and PR revisions with equivalent inputs and time bounds
in an isolated schema. A green job that skipped the test is insufficient
evidence. Record mixed causes separately, even inside a single test. Return
the CI diagnosis and any preparation plan in the shared handoff.

### Route each cause

1. **Confirmed production carryover.** Require comparable evidence that the
   base or production has the same failure independently of this PR. Record
   it and report the actual CI status. Take no PR or job action for this
   cause. If another failure has a different cause, handle it separately.
2. **Needs a matched-input replay.** Route schema preparation to the tester
   and the CI retry to the deployer, using the procedure below. Keep the
   code revision and assertions fixed while testing the input hypothesis.
   If the retry still fails, classify the remaining failures from its
   evidence. Repeat only when a new diagnosis identifies a concrete change
   to the inputs or execution. Report missing access, an exhausted retry
   budget, or inconclusive evidence instead of repeating the same run.
3. **Confirmed PR defect.** Route the smallest local fix to the developer.
   Have the tester rerun the failing check on the fix, confirm the defect
   clears, and renew affected validation. After a tester pass, the deployer commits the verified diff
   locally when authorized. Present the local commit, test results, and PR
   and run links for human review. Keep the repair local until publication is
   authorized. If a draft conversion is warranted, do it only with authority
   to change PR state. On an approved push, verify the new head and resume
   monitoring. Mark ready only when authorized and repository gates allow it.

### Prepare equivalent inputs and retry

1. Read the job definition and prior run steps through the configured dbt MCP
   server. Verify the exact PR revision, defer target, destination schemas and
   any custom schema suffixes. Check for an active writer and establish
   whether a retry reuses the schema, clears it, or recompiles its steps.
2. With the recorded authority, prepare only the necessary CI relations.
   Clone or defer unchanged inputs to the verified production snapshot.
   Where a test compares two dependent relations, rebuild the counterpart
   from the same CI parents and the same unchanged production inputs.
   For an incremental counterpart, clone the production state into the
   CI destination first when needed and replay its supported window. Preserve
   archives and existing history. Keep every write in the approved CI or
   isolated validation schema. Verify physical references after compilation
   and run the narrow assertion when practical.
3. Return the prepared schemas, exact relation mapping and check result to
   the coordinator. The deployer verifies the same head and starts the
   authorized retry via the configured dbt MCP server. Prefer retrying the
   failed step when it will reuse the prepared schema and see its relations.
   If the job resets the schema or deferral would bypass the preparation,
   use an authorized run-scoped schema or step override that prepares the
   inputs before the same tests run. Do not change the standing job or launch
   a production job. Read back the new attempt ID, status, revision, target
   and its PR-check association. If initiation returns an ambiguous result,
   look for the attempt before sending another trigger.
4. The coordinator monitors the new attempt and re-enters the diagnosis loop
   if it fails. Distinguish matched-input validation from the status of any
   original GitHub check. A local replay cannot turn a failed check green.

### Example from holiday gift reporting

The slim CI selector built line-item sales and the subscription dimension.
Its test selection also included assertions whose other inputs fell outside
the build selection. The shipping assertion still read production cost allocations, and its history assertion
still read the saved production Golden history. Recomputing allocation with
the same CI sales and production shipment inputs moved the shipping assertion
from 9,513 failures to zero. The history assertion had 60 mismatched daily
rows. Half came from one intentionally reclassified gift subscription. The
other half came from a pre-existing latest-line tie at the same timestamp,
where production and CI selected different gift flags. The tester separated
the two causes by comparing the failed subscription-day keys and tracing
each subscription to its order lines.

The preparation rebuilt allocations in the PR schema, cloned the production
Golden snapshot into the PR mart schema and replayed its 30-day window against
the rebuilt CI subscription dimension. The deployer retried the failed step
through dbt MCP on the same revision. The replay window, model selection,
and reason to choose retry over a fresh run all came from that job's
configuration rather than a workflow default.
