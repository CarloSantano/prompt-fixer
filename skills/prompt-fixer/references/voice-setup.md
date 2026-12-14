# Voice input, personal commands and hotkeys

Use this guide to set up Prompt Fixer with the dictation app and AI host you already use. There are three separate layers:

1. **Recording hotkey**: opens or stops your dictation app.
2. **Spoken trigger or text expansion**: inserts a canonical Prompt Fixer command into the composer.
3. **AI host**: recognizes the installed/selected skill and applies FIX, EXECUTE or AUTO. A text expansion is not the same as selecting a native @ plugin.

You can customize the first two layers without changing the Prompt Fixer source. Start with one comfortable recording shortcut and distinct spoken commands. Do not configure all three modes as different global hotkeys unless that actually helps and your existing tool supports text insertion.

## Ask your AI to set it up with you

After installing/selecting Prompt Fixer, send this setup request (or attach this guide and the skill if your host only supports file-based instructions):

```text
Help me configure voice commands and keyboard shortcuts for Prompt Fixer.
Read references/voice-setup.md from the installed skill (or the attached guide).
First use any already available facts, then ask me one short set of questions:
which OS, dictation app and AI host I use, my current recording shortcut,
and whether I want spoken aliases, keyboard text shortcuts, or both.
Let me choose the words and keys for FIX, EXECUTE and AUTO; suggest simple
non-conflicting options if I have no preference. Map them to canonical
Prompt Fixer commands, check the installed app/version's supported features,
show exactly where to enter them and offer a small harmless test.
If you have authorized access, make reversible settings changes and read
them back; otherwise give precise steps. Do not install extra software,
change global settings, turn on automatic sending or paid processing without
my approval. Do not claim a native @ selection or a voice test until checked.
```

The assistant should answer this setup question directly, not just rewrite it. If the necessary details are already available, ask only about remaining choices. Example choices to offer (not compulsory defaults):

| Mode | Canonical leading text | Example distinctive spoken alias |
| --- | --- | --- |
| FIX | `Tag Prompt Fixer:` | "prompt draft" |
| EXECUTE | `Tag Prompt Fixer EXECUTE:` | "prompt action" |
| AUTO | `Tag Prompt Fixer AUTO:` | "prompt mission" |

Use `vykdyk` or dictated `vykdik` as alternatives to EXECUTE. If you like a common prefix, say "Tag Prompt Fixer", "Tag Prompt Fixer vykdyk", or "Tag Prompt Fixer AUTO" and then the actual task. A custom alias must expand to the canonical command, or be mapped explicitly in the intended host's authorized instructions; the package does not recognize every invented abbreviation automatically. For a keyboard text expander, examples are `pf-fix`, `pf-run`, and `pf-auto`. Select different names if these conflict with existing shortcuts. Avoid ordinary words that could accidentally request execution.

## Configure your existing app

### Wispr Flow (macOS / Windows)
- In the menu bar or system tray, open Flow's **Shortcuts** settings. Select or add a dictation binding, press the preferred key combination, confirm it is saved, and finish. Keep the existing binding if it works. Bindings are device-specific.
- To map a spoken alias, open **Snippets** after dictation setup. Add a new item, enter the chosen trigger in **Snippet** and the canonical command in **Expansion**, then save. Use three distinctive phrases, or one neutral prefix expansion that leaves the spoken EXECUTE/AUTO suffix intact. If using a neutral prefix, do not insert a colon or instruction to rewrite before the suffix. Test longer variants and an ordinary sentence. Flow documents longest-match handling for overlapping triggers, but similar phrases can still conflict; choose distinct aliases when recognition is unreliable.
- Verify that normal dictation expands the trigger, not that a screenshot of a saved entry merely exists.
- Official guides: [shortcuts](https://docs.wisprflow.ai/articles/2612050838-supported-unsupported-keyboard-hotkey-shortcuts), [snippets](https://docs.wisprflow.ai/articles/5784437944-create-and-use-snippets).

### Handy (Windows / macOS / Linux)
- In **General**, choose your **Transcribe Shortcut** and press the desired keys. Default shortcuts vary by platform (for example Ctrl+Space on Windows/Linux, Option+Space on Mac); inspect your actual binding. Push-to-talk and toggle are different modes.
- In **Advanced / Custom Words**, add "Prompt Fixer" and other frequently misrecognized names if helpful. This is spelling assistance, not a deterministic phrase-to-command expansion. Dictate a canonical command, or use an existing text expander/host alias rule if you want a custom phrase. Do not set up a second model just to translate a short alias.
- Regular dictation is preferable. Post-processing has a separate shortcut/provider and may change your brief or incur costs; leave it off unless explicitly wanted. Do not enable automatic submission just to test.
- On Linux, supported desktop shortcuts may differ by X11/Wayland; consult the vendor's instructions.
- Official guides: [general settings](https://handy.computer/docs/general), [custom words](https://handy.computer/docs/advanced), [post-processing](https://handy.computer/docs/post-processing), [Linux setup](https://handy.computer/docs/linux).

### Lemon (macOS / Windows)
- Use the **Dictation** shortcut shown by your installed version; it keeps your spoken words rather than asking Lemon's Assistant to generate the final response. The vendor describes Fn on Mac and Ctrl+Shift on Windows; use the actual displayed binding and only remap if that version offers it.
- Add "Prompt Fixer" to the Dictionary when supported. Dictate the full command, then your task. Do not assume a dictionary or a writing-style setting is a native snippet expander.
- If your version does not expose a supported shortcut/alias editor, keep its existing recording shortcut and use literal commands or an existing authorized text expander. Do not invent a settings path.
- Official guides: [dictation versus assistant](https://www.heylemon.ai/blog/ai-writing-assistant-voice), [dictionary and personalization](https://www.heylemon.ai/blog/lemon-personalization-dictionary), [accessibility and shortcuts](https://www.heylemon.ai/accessibility).

For other dictation apps, check official documentation for the actual platform and version. Keep recording, text expansion and host invocation separate. Prefer a single maintained app and existing OS/host facilities to a new background service.

## Verify the complete path

First test in a harmless local text field, not a production terminal or an email draft. The inserted text must preserve your chosen mode and the task; an ordinary sentence must remain ordinary. Review it before submission. Then test the installed/selected skill in a new chat or a disposable project:

- FIX: "Tag Prompt Fixer: Help me phrase a request to calculate 17 + 28." Expect a prompt, not execution.
- EXECUTE: "Tag Prompt Fixer EXECUTE: Calculate 17 + 28 and return the result." Expect 45, not just a prompt.
- AUTO: "Tag Prompt Fixer AUTO: Plan a read-only check of two numbers in a sample file." Expect a bounded plan and explicit approval before any goal. If you approve, verify the host's real goal or honest fallback. Do not run a paid API or use real private project data for this smoke test.

If the transcript is wrong, fix the ASR alias or vocabulary. If the transcript is correct but the mode is wrong, check actual skill selection and host instructions. If AUTO cannot start a supported executor, that is a runtime issue, not a hotkey issue. Record the platform, app version, tested command and observed result; do not generalize one successful test to all hosts. Do not record the microphone or change a user's settings outside the requested scope.

Documentation links checked 2026-12-14. Availability, labels and defaults vary by app release. This guide provides supported setup methods, not a native voice-app integration bundled with Prompt Fixer.
