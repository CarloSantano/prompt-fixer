# Prompt Fixer

[![Checks](https://github.com/CarloSantano/prompt-fixer/actions/workflows/ci.yml/badge.svg)](https://github.com/CarloSantano/prompt-fixer/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**From rough ideas to clear prompts, real work, and approved autonomous execution.**

Prompt Fixer is a reusable workflow for your existing AI assistant. Speak or
write naturally: describe the problem, not the perfect prompt. It preserves
your intent, recovers relevant context when appropriate, chooses useful
methods and defines what a successful result looks like. Use it for coding,
product building, client work, research or personal projects.

It provides three deliberately different modes in **one installation**.
No new server, API key, background service or separate model is installed.
Your host provides model access, tools, execution, permissions and usage limits.

[Lietuviškai: pradžia draugui](docs/QUICKSTART_LT.md) ·
[Download the release](https://github.com/CarloSantano/prompt-fixer/releases/latest) ·
[Evidence and limitations](qa/README.md)

## Three modes

| Say or type | What happens |
| --- | --- |
| `@Prompt Fixer` or `Tag Prompt Fixer` + task | **FIX** — show your original request, a separately usable improved prompt, and what changed; stop before executing. |
| `@Prompt Fixer EXECUTE` or `Tag Prompt Fixer vykdyk` + task | **EXECUTE** — clarify the request and perform the authorized work using available tools; verify and report results. |
| `@Prompt Fixer AUTO` or `Tag Prompt Fixer AUTO` + task | **AUTO** — recover current project context, prepare a read-only plan, obtain one scope-bound approval, then launch a verified native Goal/persistent route when available. |

In Codex, select `$prompt-fixer` and append `EXECUTE:` or `AUTO:`. In Claude
Code, use `/prompt-fixer` with the same suffixes. A plain mention still means
FIX unless you explicitly request execution. `Fix & execute`, `vykdyk` and
the voice transcription variant `vykdik` are supported execution wording.
If both EXECUTE and AUTO are explicitly requested together, AUTO's plan gate
takes precedence. Explicit outer instructions such as "only rewrite" override
a mode alias. A quoted or discussed command does not launch anything.

Examples:

```text
@Prompt Fixer Help me turn my idea for a home inventory app into a useful prompt.
@Prompt Fixer EXECUTE: Inspect the attached CSV and produce a usable summary.
@Prompt Fixer AUTO: Continue this existing website. Recover the current build
and accepted decisions, plan the remaining work, and ask for approval.
```

For AUTO, review the plan (project, scope, model/runner, limits, acceptance
checks) and say "Approve this plan and execute" or "Paleisk pagal si plana".
It must not launch before approval. If the requested native goal/persistent
capability is unavailable, it identifies the gap and offers a compatible
scoped route or a goal handoff instead of claiming a launch. A specific model,
cloud execution, API usage and background persistence depend on the host;
a skills-only plugin does not turn them on by itself.

### What you see

FIX retains the original three-part comparison: your actual request (or a
marked verbatim excerpt), an improved prompt, and a concise change summary.
"Only the final prompt" suppresses the surrounding display. EXECUTE should
deliver work rather than a rewritten prompt alone. AUTO should deliver a
reviewable plan before execution and a verified result/receipt after approval.
A question about the plugin gets a direct answer. An empty invocation asks
for a task. Ordinary implicit use preserves the original mode. Automatic
selection depends on the host; this is not an interceptor or universal
cross-chat memory service.

### Voice input

A dictation app can transcribe the same commands as text; use an explicit
leading phrase and keep the suffix. You can say "Tag Prompt Fixer", "Tag
Prompt Fixer vykdyk" or "Tag Prompt Fixer AUTO". A spoken/text mention is not
proof that a native `@` menu selected the plugin. When needed select the skill
or plugin once in the host, then dictate. No microphone capture, voice-app
settings or auto-submit feature is installed by this package.

**Make it your own:** use the [voice and hotkeys setup guide](skills/prompt-fixer/references/voice-setup.md). It includes a copyable request that lets your AI ask which dictation app, recording shortcut and custom commands you prefer, then walk you through the supported setup and tests. No fixed hotkey or abbreviation is required.

## Quick install: Codex or Claude Code

Clone, then install into **one existing project**. Python 3.12+ is needed only
for the optional offline helper; no pip install is required.

```sh
git clone https://github.com/CarloSantano/prompt-fixer.git
cd prompt-fixer
python -B -m prompt_fixer install --host codex --project "/absolute/path/to/your-project" --dry-run
python -B -m prompt_fixer install --host codex --project "/absolute/path/to/your-project"
python -B -m prompt_fixer doctor --host codex --project "/absolute/path/to/your-project"
```

Replace the example path with your real project. On Windows use a quoted path
such as `"C:\Users\you\Projects\my-app"`; `py -3.12` may replace `python` if
that is how Python is installed. For Claude Code replace `--host codex` with
`--host claude` in each command.

| Host | Installed project folder | Invocation after discovery |
| --- | --- | --- |
| Codex | `.agents/skills/prompt-fixer/` | `$prompt-fixer` plus your request |
| Claude Code | `.claude/skills/prompt-fixer/` | `/prompt-fixer` plus your request |

Open or reload your project in the host and confirm `prompt-fixer` is in its
skills list. Try:

```text
$prompt-fixer build me an internal sales tool; choose the technical approach.
```

Use `/prompt-fixer` in Claude Code. Success means a visible comparison appears
without building the underlying app. Say "execute that prompt" to proceed, or
append `EXECUTE:` or `AUTO:` to select the other modes immediately.

The installer refuses unmanaged or user-edited installs and changes no global
settings. `doctor` verifies files and receipt, not discovery by a running host.

**Without Python:** copy the entire `skills/prompt-fixer/` folder, including its
references, into the host's project folder above. Manual copying creates no
installer receipt; manage later updates yourself.

## ChatGPT Work Mode

If your account supports creating custom plugins, download the portable ZIP
from [Releases](https://github.com/CarloSantano/prompt-fixer/releases/latest),
attach it in Work Mode with Plugin Creator available, and ask it to create a
**private personal plugin from the attached archive**. Select your own Prompt
Fixer plugin and mention it with your request.

After installation, select the plugin and use any of the three commands above.
If your account does not support private plugins, attach the skill folder
(or archive where readable) to a conversation, ask the assistant to read
`skills/prompt-fixer/SKILL.md` and relevant references, and use the same commands.
This is a conversation-scoped instruction workflow, not an installed plugin.

This depends on your account's features. An ordinary chat does not automatically
install a repository. The author's private plugin grants no access to another
account. This is a portable source distribution, not a marketplace listing.

## Update or remove

Run `git pull --ff-only` in this source checkout, then rerun installation with
`--replace`. An unchanged managed install is backed up in the target project's
`.prompt-fixer/backups/` before replacement.

```sh
python -B -m prompt_fixer install --host codex --project "/absolute/path/to/your-project" --replace
python -B -m prompt_fixer uninstall --host codex --project "/absolute/path/to/your-project"
```

Removal moves unchanged managed files to a recoverable backup. Reconcile user
edits first; the helper refuses to overwrite or remove them. No auto-update or
global configuration is added.

## Offline checks

```sh
python -B -m unittest discover -s tests -v
python -B -m prompt_fixer check --evidence
python -B qa/evalkit.py validate
python -B qa/downstream_checks.py candidate ingest
python -B qa/downstream_checks.py candidate approval
python -B tools/build_release.py
```

These commands make no API/model calls. Run outputs stay outside the source
bundle. CI checks Windows and Linux. Historical response replay is separate from
correspondence to current recorded evidence; neither executes a new AI model.
Instruction or helper-code changes invalidate current evidence.

Evidence includes a small same-model study and targeted fresh-context checks.
It does **not** establish human validation, universal activation, production
integrations, billed-token savings or improved revenue.

To compare actual caller-supplied host/API usage for the whole path:

```sh
python -B -m prompt_fixer measure examples/usage-ledger.json
```

Count fixer, execution and repair steps. The empty template reports unknown
usage; missing counts are never zero. Successful outcomes, matched conditions
and the same execution model are required. Cache/reasoning counts are subsets,
not extra totals. The helper cannot capture telemetry, verify outcomes or detect
omitted steps independently. Never publish private task data in a usage ledger.

## Design

Resolve intent, preserve constraints and selectively load references for roles,
questions, architecture, methods and completion. Distinguish assumptions from
requirements; ask questions that change a meaningful decision. Personal work
needs no business interview. Roles identify useful responsibilities, not
fictional experience. Approvals retain the exact target/recipient and reviewed
content/version. Prompt text alone does not enforce production security.

Skill locations follow the [Codex documentation](https://learn.chatgpt.com/docs/build-skills)
and [Claude Code documentation](https://code.claude.com/docs/en/skills), checked
2026-11-21. Verify actual discovery in your own session.

See [contributing](CONTRIBUTING.md), [changes](CHANGELOG.md),
[provenance](NOTICE.md), [public-distribution notes](docs/PUBLIC_DISTRIBUTION.md)
and the [MIT license](LICENSE).
