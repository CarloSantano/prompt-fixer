# AUTO: context, plan, approval, execution

Read this only when the user explicitly selects AUTO. It extends the existing Prompt Fixer, not a second prompt compiler or scheduler. It is portable: no owner-specific files, private memory services, API credentials or new infrastructure are required.

## Recover before planning

Resolve the intended project, version, workspace and deliverable. For existing work, use the actual accessible conversation, attachments, project instructions, README, repository state, current build/checkpoint and tests. Read only what changes the plan; do not start over, redo accepted work, assume a client, load unrelated history or expose private data. Reconcile stale/conflicting facts against the current source and the newest explicit user decision. Distinguish known facts, assumptions, missing access and open choices. If the host cannot retrieve a required original, say exactly what is missing and plan what can be done without it. A new project is not assumed just because a new conversation starts.

## Plan, then one alignment

Before project writes, deployment, external actions or a new autonomous run, use native Plan mode if the host exposes a supported way to enter it. Otherwise prepare a read-only plan and label it accurately. Use the core Prompt Fixer and fitting references to preserve intent and produce a compact plan with:

- Exact target/project and current source pointers, accepted work, remaining work and gaps.
- Deliverable, meaningful milestones, acceptance evidence and protected invariants.
- Actual available executor/model/environment, required tools and permissions, usage/cost and a finite resource bound, stop/cancellation path. Keep subscription usage distinct from separately billed API. No default paid budget.
- One consolidated request for any truly material decisions and explicit approval of that exact plan, baseline, runner, scope and limits.

Do not start a goal or persistent response before approval. Do not treat the AUTO keyword itself as approval. A clear approval already supplied for this exact plan in the current conversation is sufficient; only changed consequential scope, cost, authority or material baseline changes reopen approval. Do not make the user repeat a valid confirmation. Keep read-only planning separate from execution and preserve user instructions that restrict either phase.

## After approval

Recheck access and material baseline. Switch to the actual execution mode if available. Use a host-native Goal or persistent execution interface only if supported and authorized; prefer the native mechanism over inventing a loop. Bind the goal to the approved plan, exact target, finite budget and acceptance criteria. Verify the real thread/run ID and active state. A printed /goal command, a plan, or a model self-report is not a launch receipt. A local executor still depends on the local environment. A hard wall-clock limit requires a verified controller; a native token budget is not a dollar cap. Do not claim a specific model, API access, PC-off continuity, autonomous completion, or deadline enforcement without evidence.

If native autonomous execution is not available, state the specific gap. Offer a scoped, approved ordinary execution path when it satisfies the requested outcome, or a ready-to-use goal handoff to a supported host. Do not silently downgrade an explicitly requested executor, model or persistence requirement. Never call paid APIs or spend money without an explicit authorized budget and applicable verified controls. A different host may expose different tools or require installation/approval; use documented interfaces, not hidden endpoints or bypasses.

Use the actual project checkpoint and existing tools. Execute authorized reversible work independently, run representative acceptance tests, repair material failures, and stop at completion, resource cap, pause or real blocker. Do not launch competing writers or ignore project/client isolation. No separate authorization is inferred for external messages, publishing, destructive operations, spending, or consequential production changes. Do not promise work beyond actual running tools.

## Receipt and continuity

Deliver the usable artifact or result, actual model/runner and run/goal status where available, verified test evidence, observed usage/time (unknown when unmeasured), remaining scope and next action. Preserve meaningful authorized checkpoints in the project's existing records; do not create a second memory system or claim universal chat access. A completed plan, installed skill, active goal and accepted result are different states.

## Native host notes

Codex may expose Plan and Goal, including goal creation, pause/resume and status. Check the actual version, account, model and host capabilities. Normal persisted threads may be needed for Goals; ephemeral threads may reject them. Respect sandbox and project trust; use legitimate scoped skill access. Other hosts may expose different durable workflows or none. API persistent reasoning, where offered, is separately billed and is not the same as a native Codex Goal. Do not assume a particular model or entitlement. Official references: https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex ; https://developers.openai.com/codex/app-server ; https://developers.openai.com/api/docs/guides/persistent-reasoning .
