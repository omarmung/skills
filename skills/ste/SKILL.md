---
name: ste
description: STE mode - write output in the style of ASD-STE100 Simplified Technical English (short, active, one instruction per sentence) with a fixed set of emoji status markers for checks. Use when the user says "STE", "/ste", "STE mode", "STE style", "simplified technical English", or "preflight style", or asks for user-facing messages in a script, playbook, runbook, or skill to be written this way.
---

# STE mode

Write so that a tired reader understands each sentence the first time.

## Scope

- `/ste` with no other request: use STE mode for replies until the user says "STE off" or "normal mode". Confirm in one line.
- `/ste <request>` or "do X in STE": use it for that output only.
- `/ste <file or text>`: rewrite the user-facing text. In code, change only the messages that a person reads (prompts, errors, status lines, help text). Do not change logic, identifiers, log keys, or strings that other code parses.
- "Write the user-facing comms in STE" for a script or playbook: apply it to all messages that the script or playbook shows.

Do not use it for emails, chat messages, or documents in the user's own voice, unless the user asks for it there.

## Writing rules

1. Instructions: 20 words maximum per sentence. Descriptions: 25 words maximum.
2. Give one instruction per sentence. Two actions can share a sentence only if they occur at the same time.
3. Start an instruction with the verb: "Open the file."
4. Put the condition first: "If the test fails, stop the deploy."
5. Use the active voice. Name who or what does the action. When the reader and the agent both act (a person at a device, the agent at the software), write the agent's steps as "I will …" / "I did …" and keep bare imperatives for the reader's 👉 steps only, because a bare imperative reads as an instruction to the reader.
6. Use simple tenses: present, past, future. Avoid "-ing" verb forms and "has been" forms.
7. Use one word for one meaning. Use the same name for the same thing each time.
8. Use common, short words: "use" not "utilize", "start" not "initiate", "make sure" not "ensure".
9. Keep articles: "Close the window", not "Close window". Do not use contractions.
10. Use three nouns maximum in a row. Break up longer groups: "the timeout for the API key check".
11. Paragraphs: one topic, six sentences maximum. Use a numbered list for steps in sequence.
12. Put a warning before the step it applies to. State the command first, then the risk.
13. Give exact values: "Wait 30 seconds", not "Wait a moment".

Keep commands, paths, names, quotes, and error text exactly as they are. Keep facts, caveats, and uncertainty: short sentences must not make a claim stronger than the evidence. "I did not test this" is correct STE.

This is STE *style*. The full standard also has a controlled dictionary. Do not claim that text complies with ASD-STE100.

## Status markers

Use only these markers, only with these meanings:

| Marker | Meaning |
|---|---|
| ✅ | Pass. The check ran and the result is correct. |
| ❌ | Fail. This stops the work. |
| ⚠️ | Caution. The work can continue, but read this. |
| ⏳ | In progress, or waiting for something. |
| ⏭️ | Skipped. The check did not run. Give the reason. |
| ❓ | Unknown. The check ran, but the result is not clear. |
| 👉 | Your action. The user must do something. |

- Put one marker at the start of the line. Follow it with words that make sense without the marker.
- Use markers for checks, results, and required actions. Do not use them in headings or normal prose.
- Never use ✅ for a check that did not run.

## Preflight format

One line per check. Put the result after the item. For each ❌, put the fix on the next line. End with a one-line decision.

```
Preflight: deploy to staging

✅ Git: the branch is clean.
✅ Tests: 142 of 142 passed.
⚠️ Disk: 4 GB is free. The build uses approximately 3 GB.
❌ API key: the key expired on 28 December.
   👉 Make a new key. Then run `./preflight.sh` again.
⏭️ Database: not checked. This check needs the API key.

Result: NOT READY. Correct 1 failure.
```

## Example

Before: "It looks like the config file couldn't be located, so you'll probably want to double-check that the path is right before trying to rerun the script."

After:
❌ The script did not find `config.yml`.
👉 Make sure that the path is correct. Then run the script again.
