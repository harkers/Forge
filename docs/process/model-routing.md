<!-- Managed by harkers/repo-standards at revision 1b24a150. Use .repo-standards.yml overrides instead of editing this header away. -->

# Model Routing Standard

Every agent harness in the Software Factory allocates models from one policy. The authoritative, version-controlled file is [`routing/model-policy.yml`](https://forge.harker.systems/vulcan/repo-standards/src/branch/main/routing/model-policy.yml) in repo-standards. Where this page and the policy file disagree, the policy file wins. Validate, resolve, render and drift-check it with `tools/model_policy.py`.

## Execution method first, then model tier

Choose method before model. Direct commands, existing tools and deterministic scripts take precedence whenever they can complete the task correctly while preserving assurance; do not call a model or commission an agent for such work. Examples: Git/status/CI operations, known mechanical corrections, formatting, simple substitutions and predictable file operations. Apply a known correction directly in the assigned worktree. Do not launch a separate agent merely to edit a known line, fix quoting, update a value, execute a command or poll CI.

When interpretation or reasoning is needed, select the lowest-cost capable tier below. Escalate only for demonstrated complexity, a capability limitation or an existing assurance requirement. A Haiku call consuming tens of thousands of tokens for a known two-line correction is an allocation failure, irrespective of advisory token budgets.

Minimise total delivery cost, not model price alone: include initialisation and context loading, input/output/reasoning tokens, build and CI resources, repeated investigations/reviews, human intervention and elapsed time. Pass only the minimum context needed; do not send an entire repository or conversation when a bounded file set suffices. Reuse valid evidence where policy permits; do not repeat tests or reviews without a material reason or enforced requirement. This optimisation never weakens testing, independent review, CI, security or merge assurance. Execution method and assurance are separate decisions: a mechanical correction may use direct execution while its security-sensitive context still requires complex independent review. Review tier follows risk, not line count.

Owner revision 2026-11-28: prioritise the lowest-cost capable model.

| Tier | Use it for | Anthropic | OpenAI | Effort | Advisory budget per delegated task |
|---|---|---|---|---|---|
| `deterministic` | Direct Git/status/CI/API operations, known mechanical corrections, formatting, simple substitutions, predictable file operations. No model or agent. | none | none | none | none |
| `mechanical` | Administration, evidence collection, repository exploration or straightforward documentation that needs limited interpretation and cannot be done deterministically. | Haiku | Luna (`gpt-6-luna`) | `low` | 5,000 to 20,000 tokens |
| `local` | Bounded, single-turn, assertion-checked subtasks only, for task kinds with a qualification record. | none | none | n/a | proportionate |
| `routine` | Limited-interpretation implementation, straightforward defect investigation, tests, features and documentation. | Haiku | Luna (`gpt-6-luna`) | `low` | 5,000 to 30,000 tokens |
| `standard` | Coordination, substantive analysis, implementation needing broader contextual reasoning, ordinary independent review. | Sonnet | Sol (`gpt-6.2-sol`) | `medium` | 20,000 to 60,000 tokens |
| `complex` | Complex implementation, difficult debugging, security-sensitive analysis, advanced review, migration assurance and data preservation. | Opus | Astra (`gpt-6.2-astra`) | `high` | 40,000 to 100,000 tokens |
| `exceptional` | Work demonstrably beyond lower tiers: exceptional architecture, security and reasoning challenges. | Fable | highest suitable approved model: `gpt-6.2-astra` (nothing higher is exposed) | `high` | 60,000 to 150,000 tokens |

Budgets are advisory planning figures, not kill limits. The `local` tier may be used only for task kinds listed under `qualified_for` in the policy, each backed by a qualification record made under [model-evaluation.md](model-evaluation.md). The list is empty until such a record exists.

## Rules

1. Every delegated launch names its tier, and the harness identifier that tier resolves to. A launch never inherits the coordinator's or session's model.
2. When a model is needed, mechanical and routine work, including implementation, testing and documentation, defaults to the mechanical/routine models (Haiku, or Luna on OpenAI harnesses). Verified free/low-cost OpenCode models in the catalogue may be used for suitable tasks when qualified for the task kind and permitted by data classification, provider authorisation, capability, availability and total delivery cost; they are provisional hypotheses until promoted by measured representative-task evidence. Directly executable work uses the deterministic method and no model or agent.
3. Escalate only when task complexity, a demonstrated capability limitation or an existing assurance requirement justifies it, and record the reason in the WorkItem or PR. No escalation after an ordinary defect, failed test or routine review finding: fix it at the same tier.
4. No silent fallback. A deliberate fallback to another tier or model is recorded in the WorkItem or PR with the reason. Transient unavailability or rate limiting uses bounded retries and qualified fallbacks only; no uncontrolled retry loops and no unbounded escalation to paid premium models. Unapproved providers must not receive sensitive repository content; free/low-cost OpenCode models remain public/synthetic-only until provider data-handling terms are verified and recorded.
5. Coordinators default to `standard`. For work needing a model, delegate suitable work to cheaper tiers rather than using the more expensive coordinator session; complete direct deterministic tasks directly, without an agent. `complex` is permitted only where the orchestration itself is complex (multi-repository release coordination, architecture decisions, security-critical or data-preservation judgement); `exceptional` only with a recorded reason.
6. `complex`, `exceptional` and specialist models are reserved for work that genuinely needs them.
7. Use the lowest suitable reasoning effort the model supports: the tier's `effort`. No global default of `high`; `check` reports `high` or above on a mechanical, routine or standard default as drift.
8. Apply the direct-first execution method above. No agent is allocated solely to wait for CI or to poll: that is `deterministic` work.
9. Reviewer tier follows change risk (`standard` for ordinary independent review, `complex` for advanced, migration, data-preservation and security-critical review), and reviewer independence is preserved as in [review.md](review.md).
10. Local models: bounded, single-turn, assertion-checked subtasks only (see below).
11. Pricing and capability claims not backed by a qualification record are marked `provisional: true` in the catalogue, with their source.

## Qualification evidence from delivery

Qualification evidence is gathered from genuine delivery tasks, not from a standalone benchmarking programme. When a delegated task finishes, record in the PR or WorkItem: model, tier, task kind, outcome, retries and tokens used. A model earns or loses a tier or a `qualified_for` entry from that record under [model-evaluation.md](model-evaluation.md).

## Enforcement is stated, not assumed

Choosing direct execution versus a model is instruction-only: current harnesses have no task classifier that can decide whether a direct command is sufficient. `tools/model_policy.py validate` checks the canonical hierarchy; existing model render/check and Claude Code's hook enforce supported model-configuration rules, not task-to-method choice. Do not describe this policy as a runtime guard. An instruction is never described as technical enforcement.

| Harness | Enforcement | Mechanism |
|---|---|---|
| Claude Code | technical (once installed) | `PreToolUse` hook on the Agent tool rejects a launch with no explicit `model`, an alias outside the policy, or a fork (forks inherit the session model); `model:` and `effort:` frontmatter in agent definitions. The hook checks that a model is named, not that the right tier or effort was chosen. |
| OpenCode | technical (per agent) | Per-agent `model` in `opencode.jsonc`, effort as the `#variant` suffix: `fast` (Haiku `#low`, mechanical and routine), `medium` (Sonnet `#medium`, standard), `heavy` (Opus `#high`, complex), `general` (`gpt-6.2-sol#medium`, standard), plus an explicit top-level `model` on the `standard` tier. Free and low-cost OpenCode models are listed in the catalogue only, as provisional entries (availability and qualification status recorded there); no tier routes to them until measured evidence qualifies one. `check` reports drift, any top-level model other than the policy default, and any agent or `small_model` on an unqualified local model. Whether the session picks the right agent for a task is instruction-based. |
| Orca | technical | Role settings, format `harness[:model][@effort]`: `codingAgent` routine (`claude:haiku@low`), `planningAgent` standard (`claude:sonnet@medium`), `reviewAgent` the catalogue's review route. |
| WorkHub | instruction | `execution.preferred_model` names an explicit tier, never `inherit`. Current CLI creates WorkItems with `inherit` and has no update option for that field; coordinators must set a tier before dispatch. `model_policy.py` cannot inspect WorkHub records or block dispatch. |
| Codex | instruction (explicit global default configured from the policy) | `model` and `model_reasoning_effort` in `~/.codex/config.toml` are set to the `standard` tier (the global model is what an interactive coordinator session uses) and drift-checked. Per-task tier selection is by `--profile <tier>` (each profile is a separate `$CODEX_HOME/<tier>.config.toml` file, rendered by the tool; verified in codex-cli 0.172.0 and 0.166.0 help) or `-m/--model` with `-c model_reasoning_effort=...`. A launch without either runs on the default, so tier choice is instruction-based. |
| Pi | instruction (explicit global default configured from the policy) | `defaultProvider`, `defaultModel` and `defaultThinkingLevel` in `~/.pi/agent/settings.json` are set to the `standard` tier and drift-checked. Per-task tier selection only by the per-invocation `--model <provider/id>[:<thinking>]` and `--thinking` flags (verified in pi 1.6.1 help); Pi has no profiles, so tier choice is instruction-based. |

Claude Code tool names are case-exact: the hook matches `Agent` and `Task` exactly, so a differently cased name is not an Agent launch. Residual, by design: if the hook's stdin is malformed JSON that does not contain the exact `"tool_name": "Agent"` (or `"Task"`) text, the hook fails open, so unrelated tools are never blocked by an unparseable event. Malformed input that does contain it fails closed.

Every harness with a global default model has it set explicitly to its policy `default` (the `standard` tier, with its effort); none is left to the operator or the vendor. The OpenAI-family models behind the OpenCode default and `general` agent, every Codex and Pi tier, and the OpenCode free/low-cost map are defined once in the `harness_models` section of `routing/models.example.yaml` and referenced from the policy as `{catalogue: <name>}`. The catalogue records cost, availability verification, qualification status and data-handling constraints. Entries without a qualification record are `provisional: true` hypotheses; they are not promoted by price or positioning alone.

No autonomous operation on a local model. An agent bound to a local model (`local/*`, `mlx-broker/*`) is compliant only if that model has a qualification record listed in the policy's `tiers.local.qualified_for`, and then only as a bounded, single-turn, assertion-checked subagent (`mode: subagent`), never the default, `general`, `compaction` or another primary agent. Compliant replacements: `compaction` uses the `mechanical` tier, `default` the `standard` tier.

The Orca `reviewAgent` role names a capability route and the harness that runs it, not a model: `render` and `check` read the model from `routing/models.example.yaml`. `validate` fails if a policy value is a literal model identifier that the catalogue also names.

Render installable configuration with `tools/model_policy.py render --harness claude-code|opencode|orca|codex|pi --out <dir>`, and detect drift in an installed configuration with `tools/model_policy.py check`.

## Related standards

- [model-evaluation.md](model-evaluation.md): how a model earns a tier or a capability route.
- [model-residency.md](model-residency.md): how a selected local model is loaded and kept resident.
- [review.md](review.md): review stages and the capability routes (`REVIEW_FAST`, `SECURITY_REVIEW` and others). Their tiers are in the policy's `capability_routes`; their concrete models are in `routing/models.example.yaml`.
