<!-- Managed by harkers/repo-standards at revision 51543ead. Use .repo-standards.yml overrides instead of editing this header away. -->

# Delivery governance: autonomous merge authority

Status: in force (owner decision "Standing Autonomous Delivery Authority", 2026-11-26). Amended 2026-11-27 (owner
directive "Simplify Governance and Restore Autonomous Delivery": development is not execution). A change to this
document takes effect when the repo-standards PR that carries it is merged by the owner route (`tools/governance_owner_merge.py`),
which the owner has delegated for a reviewed PR inside an approved plan or issue (decision
`docs/governance/decisions/2026-12-04-owner-merge-delegation.md`). Amended 2026-12-05: standing operational authority,
the coordinator as delegated operational proxy, per-release deployment authorisations (decision
`docs/governance/decisions/2026-12-05-delegated-operational-authority.md`), and distributed decision
authority (owner instruction 2026-12-05). Amended 2026-12-18 (owner decision "Review Policy and Cost Reduction"): independent AI review is
no longer required; self-review is the default and sufficient review. Where this document still says "independent" review or
an `sf-reviewer` approval, this amendment supersedes it. Amended 2026-12-25 (owner decision "agents own CI, testing and
delivery"): central CI is not a merge dependency; required checks are the agent's own validation of the exact final
revision (decision `docs/governance/decisions/2026-12-25-agent-owned-validation.md`). Where this document or a
repository instruction still asks for green central CI, this amendment supersedes it.

This is the only statement of who may approve or merge. It supersedes any per-repository, per-agent or per-tool
wording. Other instruction files (agent definitions, `AGENTS.md`, `CLAUDE.md`, Codex and OpenCode instructions,
reviewer and coordinator prompts) point here and do not restate approval requirements; where one of them disagrees
with this document, this document wins and the other file is corrected.

## Principle

If the work is authorised, self-reviewed, tested and every applicable gate passes, it is merged and the next task starts. Human intervention is exception-based.

Developing software is not the same as executing a privileged production operation. Writing, testing, reviewing and
merging code that supports a privileged operation (migration code, schema definitions, rollback tooling, deployment
tooling, their tests and documentation) is routine. Running that operation against production (a deployment, a
migration, a backfill, a rollback) is governed by its own execution authorisation, and merging the code never
grants it.

## Roles (kept separate)

| Role | Does | Must not |
|---|---|---|
| Implementer | writes the change, opens the PR, records evidence | post forged approval evidence |
| Implementer (self-review) | reviews its own final diff at the exact head, verifies acceptance criteria, assesses regressions, fixes defects, comments `Self-review: <full head sha>` | call self-review independent review; fabricate approval |
| Independent reviewer | optional: only when the owner explicitly authorises it or a non-discretionary obligation requires it; no paid reviewer is invoked automatically | be introduced as a default step |
| Coordinator | runs the PR gate and merges when the conditions below hold; progresses to the next task | merge outside the gate; widen its own remit; impersonate the owner or a reviewer |
| Owner | decides the exception classes below; approves changes to this policy | be asked again for something already authorised |

Roles are separate even where one forge account carries several of them: the forge refuses an author's own
approval, and an approval written as text by the token holder proves nothing. A review is reported for what it is; a
self-review accepted by a repository's merge policy (`self_review_logins`) is never called independent review.

The Software Factory service identities (`sf-agent`, `sf-reviewer`, `sf-coordinator`, `sf-planner`) are retired (owner
decisions 2026-12-15 and 2026-12-16). Agents author commits under their own legitimate identity (`AGENTS.md`,
"Attribution and work claims") and act on Forgejo with the owner's `vulcan` token over HTTPS, read inside the calling
process (`docs/process/secrets.md`). The reviewer is whoever the repository's merge policy names. Protection files and
tools that still name a retired identity describe configuration being retired, not a requirement on agents; changing
live branch protection remains an exception class below. Historical commits are not rewritten.

The master coordinator acts as the owner's delegated operational proxy: it sequences and dispatches work, decides
routine delivery questions and carries out operations the owner directs in its session. Its direction is not owner
approval, and the delegation never moves the owner's credentials. Agents never use the owner's SSH keys, use the owner's
Forgejo token only as described above, and never read `zeus-backup-age-identity`. An
operation that needs the owner's identity on a host is run by the owner, or by an identity the owner has authorised for
that operation.

Decision authority is distributed. An implementer resolves routine technical decisions inside its assigned scope, and a
decision is resolved at the lowest competent authorised level: multiple viable options are not by themselves a reason to
escalate. The master coordinator keeps the delegated authority for cross-project decisions, conflicting requirements,
prioritisation, resource allocation and material engineering trade-offs, and resolves an agent stopped on a decision it
could have made. When analysis is needed it is delegated to an existing specialist agent or an ephemeral subagent on the
cheapest adequate model, with the decision and its constraints stated and a recommended resolution with evidence returned;
the delegator decides, resumes implementation at once and continues unrelated work. Analysis is not approval: it creates
no permanent decision-making agent and no gate, and it never replaces independent review. The exception classes below,
enforced permissions and owner-only paths are unchanged. Success is measured by completed work and reduced owner
intervention, not by decisions recorded.

## Automatic merge conditions (routine class)

A PR merges without further human approval when all hold:

1. It sits inside an approved plan or design (issue or plan linked).
2. Its acceptance criteria are met and its `Verification:` block carries evidence for every level its risk class requires.
3. Every required check passes on the exact head commit, run and recorded as in "Required checks" below.
4. The implementer's self-review is recorded against that same head commit (a new commit makes it stale). It is described as self-review, never as independent review.
5. Material findings are resolved. Non-blocking findings are addressed, or recorded as follow-up issues linked from the PR.
6. Security scans and repository-standards checks pass.
7. No reviewer has an unresolved request for changes.
8. No exception class below applies.

A self-review with only non-blocking nits satisfies condition 4 once condition 5 is met. Where an independent review is owner-authorised or
obligatory, its approving review additionally counts and a request for changes still blocks.

## Required checks: agent-owned validation

Owner decision 2026-12-25: agents own CI, testing and delivery. Testing is mandatory; central scheduling is not.

- The agent runs the repository's required checks itself on the exact final revision: build and tests, the secret scan,
  SAST and the repository-standards checks that apply to it.
- Before merging it records the commands, their results and the full commit SHA on the pull request. A failed check, or a
  check that could not run, is not a pass. A new commit needs a new run.
- Central workflows may still run; their result is information. A failure they show is still a finding to resolve.
- Branch protection requires no centrally scheduled context. A repository may require an agent-owned status
  (`guv/validate`, `agent-ci / verify`). No tool or agent restores a central one without the owner's explicit
  authorisation, recorded as `owner_authorised_central_ci` in the protection configuration: an object with `quote` (the
  owner's words), `date` (YYYY-MM-DD) and `decision` (a link or note name). `--apply` uses only configuration that is
  committed and unmodified on `main`.
- Merges are not forced to get round a failed or missing check. The owner route for protected files is unchanged.

## Changes that need no build or test run

A build or test run is needed only when a pull request changes something a machine runs or reads:

- source code, tests or their fixtures;
- CI workflows, build configuration, dependency manifests or lockfiles;
- deployment, infrastructure or release configuration;
- a protected path, a file the standards sync manages, or a file a tool or an agent reads or executes (for example
  `AGENTS.md`, `standards/`, policy and schema files).

Every other change merges without one: prose documentation, plans, specifications, research, decision records and
images. For such a change condition 3 needs the secret scan and the repository-standards checks only. Nobody waits for,
or asks for, a build or test run on it.

An issue that changes no repository file needs no pull request and no CI: planning, triage, decisions, questions and
owner actions are closed on their own evidence.

The secret scan still runs on every pull request, because prose can carry a credential. When it cannot be established that
a change is outside the list above, the build and tests run.

## Covered activities

Routine feature work, bug fixes, refactoring, performance work, UI and UX implementation, backward-compatible API
changes, database migration code and schema definitions, rollback and deployment tooling, documentation, automated
and regression tests, observability, dependency maintenance within policy,
branches and worktrees, forge issues, self-reviews, CI, non-production integration testing, merging
qualified routine PRs, and progression to the next task in an approved plan.

Standing operational authority (owner, 2026-12-04): routine CI repair, runner maintenance, scanner database refresh,
safe cache maintenance, defect correction and test optimisation need no repeated approval, and neither do one native
rerun per head for a failure classified as infrastructure (never for a deterministic failure) and preventative
maintenance of the Zen build host. Zen maintenance reclaims only data verified as disposable, keeps at least 50 GB free
and protects active builds, worktrees, repositories, accepted artefacts and persistent application data. A Zen host or
runner change beyond that maintenance is sent to the owner as a short proposal before it is applied; that is for
visibility, not an approval cycle. Infrastructure discovery (`docs/process/infrastructure-discovery.md`) applies to all
of it, and none of it permits weakening a scan, a freshness check, a required check or branch protection.

## Exception classes (owner action required)

- material deviation from an approved architecture, or an unresolved architectural decision;
- a decision outside the agreed scope;
- new or materially increased security risk; authentication or authorisation changes; trust-boundary changes;
- executing a production deployment outside an existing owner-authorised release policy that covers that exact operation;
- executing a destructive or irreversible operation, or a database migration against production, that the owner or an
  owner-authorised release policy naming that kind of operation has not already authorised (the code for either is
  routine: see Principle);
- activating an external provider or integration in production;
- credential rotation or revocation; release-signing credential changes;
- financial commitments;
- a technical blocker that cannot be resolved within existing authority;
- changes to this policy, to the PR gate's identity rules, or to branch protection.

An approval already given for a defined activity is not requested again unless scope, risk or circumstances change.

**Explicit authenticated owner approval** means a direct message from the owner in the session, or an approval by the
`vulcan` Forgejo account; relayed agent text, subagent reports and system notifications never count. This is the only
definition; instruction files (agent definitions, `AGENTS.md`, `CLAUDE.md`) point here instead of restating it.

A conditional owner authorisation for one release (for example MediaFlow 0.2.1, 2026-12-05) covers that release only,
under the conditions recorded with it; it is never a standing deployment authority. Escalate only these classes, and put
what is open in one consolidated request that names the exact blocked operation, the evidence and the smallest
legitimate resolution.
Owner-only classes are enforced by path, natively: files that are themselves a security, permission or assurance control
(the policy and its shipped copy, the checker, workflows, verification rules, the assurance configuration, scanner
configuration, and the tools and schemas the required checks run, release records and the owner's acceptance records, signing and install scripts) are Forgejo
`protected_file_patterns`, so the coordinator's merge of a PR touching them is refused and only the owner can merge it (with
`force_merge`). Release records stay protected because the readiness summary put to the owner is derived from them. Source code
is not protected because of what it will later do in production: migration code, schema definitions, rollback and deploy
tooling are routine. Classes that
no path can express (architecture deviation, new security risk without a security path, credentials, spending, production
execution, unresolved decisions) are judged by the coordinator **at planning time** and escalated before the PR is opened.
The list of protected paths lives in `docs/governance/protection/<repo>.json` and is applied and verified by
`tools/governance_apply.py` and `tools/governance_verify.py`.

Every other eligible repository is enrolled from `docs/governance/protection/fleet.json` (owner-only: profiles,
exclusions, protected paths) and `docs/governance/enrolment/repos.json` (routine: which profile a repository has), by
`tools/governance_fleet.py` (dry run by default, idempotent, reads each repository back). It has two profiles:

- `coordinator`: the rules above in full. Given by listing, to a repository where a merge does not itself
  deploy. A repository with this profile is in the same position as one whose `merge-policy.json` says `native`: the
  coordinator merges a qualified routine PR without asking. Where the repository has no gate script, the coordinator
  confirms that the approving review's commit is the PR head and merges with `head_commit_id` pinned to it.
- `owner-merge`: agents propose and review; the owner identity merges (owner decisions 2026-12-02 and
  2026-12-04). The default for the governance sources, repositories whose merge triggers a deployment (standing release
  policy, 2026-12-04, for any merge that passes the gates here) and repositories not listed otherwise. It is not a fixed
  profile for infrastructure as such: an infrastructure repository moves to `coordinator` by listing, the same as any
  other repository (`docs/governance/enrolment/repos.json`; `zeus-infra` and
  `zeus-config` are both `coordinator`). Executing a migration or other destructive production operation is not part of
  that policy. Moving a repository to `coordinator` is a one-line change to the routine file, reviewed and merged like
  any routine PR.

In both profiles no independent approval is required (owner decision 2026-12-18): required approvals are 0, the approvals
whitelist is off and rejected reviews do not block. Required checks, protected paths and the merge whitelist still apply.

Archived repositories, pull mirrors, empty repositories and the repositories the file excludes by name (restricted
stores, client material, test fixtures) are not enrolled. No service identity is a repository or site administrator,
except the delegated provisioning identity (`forgejo-sf-provisioner`, `write:admin` and `write:repository`, owner
decision 2026-12-04) that `governance_apply.py --create` uses, only to create a repository in the owner's namespace and
apply its initial protection, collaborators and settings (`docs/runbooks/governance-protection.md`, "Provision a new
repository"). It takes no delivery action — no review, no merge, no ordinary administration — and its remit is
unchanged by this document.
A standards sync carries content that was already reviewed and merged in repo-standards, so its PR in each repository
is not read again; it is proved identical instead. The sync refuses to push from anything but a clean checkout of
repo-standards `origin/main`. Before merging, the sync itself validates the PR's exact head: its whole tree is the one
rendered (any extra or altered file fails), and the documented gitleaks check (`secrets.md`, central configuration)
passes over the commits the PR adds. It posts the commands, results and full head SHA on the PR, then sends a plain
merge pinned with `head_commit_id`. If a scan tool is missing, a check fails or the record cannot be posted, it does not
merge. It never sends `force_merge`: a refused merge is reported and the PR stays open. The checks are mechanical, not a
review, and never an approval. `forgejo_sync.py --attest` (optional) records the tree comparison alone.

Managed files are protected paths in a `coordinator` repository (and `mediaflow-posters`), so there the plain merge is
refused. The owner route stays a separate, explicit command, delegated by the 2026-12-04 decision when the head's tree is
the rendered one: `tools/governance_owner_merge.py vulcan/<repo> <pr> --head <sha>`, run after the sync has recorded its
validation. Central workflows are not required of a sync PR; where one runs, its result is information.

For every repo-standards PR, the owner made reviews optional on 2026-12-14 (#313). The required
checks must pass on the current head. Review requests and rejections do not block merging. The coordinator
can merge routine changes once checks pass and the branch is current. Everything that enforces security or assurance, or
that tells agents how they are governed, is an owner-only path there: workflows, hooks, policy, the verifier, its
toolchain and its deployment, the sync and its templates, tools, schemas, profiles, the enforced-rule coverage
baseline, agent definitions and contracts, the governance, review, security, evidence and runtime-contract standards,
ADRs and `docs/governance/protection/**`. The routine file can give a repository a profile and
name its agent-owned status contexts, nothing else; it cannot name a repository the protected file lists or excludes, and a
`coordinator` entry takes effect by listing. The tool keeps the agent-owned contexts a rule already requires and removes
central ones. For owner-only paths, the owner uses
`tools/governance_owner_merge.py` after checking CI and branch currency. It tries a normal merge
of the pinned head first. Only a refusal solely for protected files permits the owner override
on that same head. Other repositories keep their own review requirements.

Forgejo enforces `block_on_outdated_branch` wherever a repository's protection
sets it: true in repo-standards' own `coordinator` profile protection (this repository's), not set at all by the fleet
`owner-merge` profile, and `false` for `vulcan/mediaflow` and for the coordinator repositories named in
`fleet.json` `merge_queue` (owner, 2026-12-10, merge queue). There the queue tests `main` merged with the pull request
before it merges; that is the compensating control, and it is procedural: `vulcan` can still
merge a branch that is behind directly. Name a repository only once its required workflows run on `gitea-mq/**`.
A `force_merge` sets that rule aside along with every other
check the forge would otherwise make. Separately, when the coordinator uses the owner identity rather than the owner
doing so directly, the master-coordinator mandate of 2026-12-03 requires a current branch as a condition of that
delegated use, in addition to the four preconditions above; this document does not relax that requirement.

Known limit, not closed by this document: a commit status or a recorded result is the agent's own statement; on this
forge any identity with write access can post either. That is accepted by the 2026-12-25 decision. A `coordinator`
rule ignores stale approvals, so an approval never counts for a head the reviewer did not see.

Reviewers and coordinators apply the conditions and exception classes as written and do not add a gate this document
does not list. Migration, schema, rollback and deploy source is not owner-only because of its subject matter. The
exception classes above still apply to a change on any path, protected or not: a reviewer who sees one records
request-changes, naming the class, until the owner's decision is linked from the PR. Migration, schema, rollback or
deploy source is never such a class by itself.

Because migration code merges as routine work, the execution authorisation carries the control: the evidence put to
the owner for a production release names every pending migration, and any other change that alters or deletes stored
data at start-up or on deploy without a user action (schema version before and after, the migration and rollback
scripts, and the rehearsal evidence), before anything is executed. A service that migrates at start-up executes every
merged migration on deploy, so a deploy that carries a pending migration is a migration execution: a release policy
authorises it only if it names migrations explicitly; otherwise the owner approves that release on evidence that
lists them.

## Mechanical enforcement

Forgejo's native protection is the enforcing layer. `pr-gate.py status` and `queue` read readiness only (verification
evidence, derived CI, head pin, advisory owner-only paths); its `merge` subcommand performs the merge itself once
the native-mode identity and head-pin checks pass (refusing to run as the owner login unless `--owner-escalation` is
given), and its `rerun` subcommand reruns one head's failing job, restricted by policy to a failure classified as
infrastructure. Verified empirically with the service identities: see
`docs/governance/proposals/forgejo-identities-and-protection.md` for the results, including what did not pass.

| Rule | Enforced by | Status |
|---|---|---|
| Self-review of the exact head is recorded; no independent approval is required | the PR author's `Self-review: <sha>` comment | advisory |
| Only the coordinator (or owner) merges; implementers cannot push the default branch or merge | Forgejo whitelists | enforced when protection is on |
| Required checks | the agent's run on the exact head, recorded on the PR; agent-owned status contexts where a rule names them | advisory, enforced where a rule names a context |
| Owner-only classes (policy, gate, workflows, verification rules, assurance configuration and tools, release and owner acceptance records, signing) | `protected_file_patterns`; push disabled for everyone; owner merges with `force_merge` | enforced when protection is on |
| Verification evidence for the PR's risk class | the checker (`Verification:` block) | enforced for merges that go through the checker; a direct merge-API call by the coordinator bypasses it (the native rules still apply) |
| The coordinator cannot change its own policy or checker | those files are protected paths | enforced when protection is on |
| Deploy tooling, migration code and schema definitions are routine; executing a deployment or migration against production, secrets and trust boundaries are not | no path protection for the code; execution needs its own authorisation (owner approval for that release, or an owner-authorised release policy covering that exact operation) | execution judged by the owner |
| Exception classes that no path expresses (authentication, trust boundary, architecture, spending) | the reviewer's request-changes (blocks natively) and the coordinator's reading of condition 8 | advisory: depends on the reviewer and coordinator noticing |
| Release evidence names pending migrations before execution | the deploy plan and the release request | advisory until the readiness tooling lists them |
| Material findings resolved; non-blocking nits recorded as issues | the implementer's self-review | advisory |
| Reporting rules | this document | advisory |

### Checks that apply to only some changes

- An agent may leave out a check only when it has established that nothing the check reads has changed, including shared
  files outside the component. When it cannot tell, the check runs.
- A workflow that still runs as information selects inside the workflow; its `skipped` is not evidence that a check
  passed.
- Where the owner has authorised a required central context, its workflow reports on every pull request: no `paths` or
  `paths-ignore` filter on the `pull_request` trigger, or the context stays pending.
- Tests are never weakened to obtain a pass.

## Creating a repository

The 2026-12-06 `sf-secrets create-repo` proposal was never enabled and is withdrawn with the Software Factory.
Repositories are created by the provisioning route above.

### Repositories outside `vulcan/`: what the tooling needs first

The governance tooling assumes one owner today, so a repository in `harker-systems` cannot yet be enrolled:

| Where | What assumes `vulcan` | Change needed |
|---|---|---|
| `docs/governance/protection/fleet.json` | one `"owner": "vulcan"` for the whole file | a list of owners, or one fleet file per owner (owner-only path) |
| `docs/governance/enrolment/repos.json` | repositories keyed by bare name | key by `owner/name`, or one file per owner, so equal names under two owners cannot collide |
| `tools/governance_fleet.py` | skips any repository "not owned by" the fleet owner; lists with `/user/repos` and filters by that owner; builds every path from it | iterate the owners; list organisation repositories with `/orgs/<org>/repos` |
| `deploy/factory-knowledge/index.py`, `webhook.py` | `OWNER = "vulcan"` | accept the configured owners |
| Protection profiles | approval and merge allow-lists name users (`vulcan`) | none expected: the same users exist in the organisation through its teams; confirm on the first enrolled repository |

`sync/targets.yml` and `sync/forgejo_sync.py` already take `owner/name` and need no change. The Keychain account
`vulcan` in the governance tools is the owner's identity, not a repository owner, and stays.

Whether the provisioning identity described above (`forgejo-sf-provisioner`, administrator scope) is withdrawn once
organisations are in use is an owner decision.

## Audit record (Forgejo)

Forgejo is the audit record (owner decision 2026-12-01). For every merge the pull request, its reviews and commit
statuses and the linked issue show: implementer identity; self-review (or an owner-authorised independent reviewer identity); the applicable policy and its
revision (the repo-standards revision stamped on the managed files at the merged commit); the exact reviewed commit; CI
evidence per context; acceptance criteria and their status; the merge decision and the merging identity; outstanding
non-blocking findings and their follow-up issues. Nothing is copied into a second ledger.

## Reporting

Report outcomes, not activity: deliverables, merged PRs, test and assurance results, milestone progress, genuine
blockers, material risks, and decisions that need a human. Do not repeat an unchanged waiting state. Do not end a
report by asking whether to continue: continuation is the default.

## What this replaces

See the conflict register in the PR that introduced this file. In short: the "owner approves each merge" and
"agents must not infer merge permission from a passing review" wording is replaced by the conditions above; the
2026-11-22 decision-coordinator grant (MediaFlow merges) is subsumed and generalised: it stays in force for a repository until that repository's merge policy is in `native` mode, and ends there, so that two approval models never run at once; per-agent instruction files
point here instead of restating approval rules.
