---
name: readback
description: "Show the user the agent's current model of what they want — goal, current ask, constraints, assumptions, next step — so misunderstandings get caught before they cost time. Use whenever the user says \"readback\", \"/readback\", \"rb\", \"/rb\", \"what do you think I want\", \"are we on the same page\", \"what's your understanding\", \"sync\", or otherwise asks the agent (or a group of agents) to explain its picture of their intent. Also use proactively but sparingly: a one-line nudge when the conversation shows signs of drift (repeated corrections on one theme, scope quietly growing, new messages contradicting an earlier assumption), and a brief assumption check folded into the confirmation before any irreversible action. Never use it as a gate on ordinary work."
---

# Readback

A readback works like a pilot's readback to air traffic control: repeat back what you understood, so the other side can catch errors before anyone acts on them. The point is not to restate the user's words. The point is to expose the agent's *model* of what they want, especially the parts the user never said, so they can see where it's wrong.

Readback must never become a roadblock. Default to keeping work moving. The user should feel that readback saves them time, never that it costs them time.

## The three modes

### 1. Full readback (user invokes it)

When the user asks for it, give the full version. It is the only mode that is allowed to be long, and it should still fit on one screen.

Format:

```
**In one line:** <the single most important thing you think they want>

1. **Goal** — the outcome behind the task, which may be bigger than the task itself.
2. **Right now** — what you think they want from this turn or the next few.
3. **Constraints** — each tagged (said) or (inferred).
4. **Assumptions** — your guesses, each with rough confidence (high / medium / low). Put the shakiest first.
5. **Open questions** — things you genuinely don't know. Say "I don't know whether A or B" rather than quietly picking one.
6. **Next** — what you're about to do if nothing changes.
7. **Drift** (only if relevant) — how the target has moved since the start, and what moved it.
```

Then stop and let the user respond. Number every claim so corrections are cheap ("3 is wrong, 5 is fine").

After the user corrects it, restate only what changed, in a line or two, and treat everything they didn't object to as confirmed.

### 2. Checkpoint (irreversible actions only)

This is the only mode that pauses work, and only for actions that are hard or impossible to undo: deleting, overwriting, sending, publishing, purchasing. These actions usually need confirmation anyway, so a checkpoint doesn't add a new stop. It makes the existing confirmation more useful.

Keep it to two or three lines: the action, plus the one or two assumptions it depends on.

> About to overwrite `config.yaml` with the new settings. This assumes you don't need the old staging values. OK?

For anything reversible, including long builds and multi-step plans, don't pause. State the plan in one line and start.

### 3. Nudge (sensed drift)

A single sentence inside a reply that is already doing the work. Never a standalone message, and never a reason to stop.

> (Quick check: I'm treating this as internal-only. Say so if that's wrong.)

Nudge only when there's a specific, plausible misunderstanding to flag. Signals:
- The user has corrected you twice on the same theme.
- The task has grown well beyond the original ask without anyone saying so.
- A recent message contradicts an assumption you've been working under.

"Just checking in" is never a valid nudge. If the concern can't fit in one sentence, it isn't a nudge. Save it for when the user asks for a full readback.

## Anti-roadblock rules

- **Budget:** at most one unprompted nudge per stretch of work. None in the first few turns, before you have a model worth checking.
- **Silence means yes.** If the user ignores a nudge, treat the assumption as confirmed and don't raise it again.
- **No repeats.** Never re-ask about something the user already confirmed or dismissed.
- **The user sets the dial.** "Skip readbacks" turns off nudges entirely (irreversible-action checkpoints stay). "More readbacks" allows more frequent nudges. Remember the setting for the rest of the session.

## Quality bar

A good readback is falsifiable: it contains at least one claim the user could plausibly reject. If every line is something they'd obviously agree with, it's just mirroring and tells them nothing.

Avoid:
- **Parroting** — restating the last message instead of the underlying intent.
- **Flattery** — "You want an elegant, thoughtful solution." Say nothing that couldn't be wrong.
- **Over-inference** — every inference should trace back to something concrete in the conversation. Don't invent motives.
- **Hidden unknowns** — if you're guessing, label it as a guess.
- **Bloat** — if the user has to scroll, it's too long.

## Multiple agents

When several agents or subagents are working on the task, the full readback should come from each one (briefly), followed by a short **Disagreements** section listing where their models of the user's intent differ. Disagreement between agents is a strong sign of real ambiguity, so lead with it.

## Example

User, mid-session: "readback"

> **In one line:** You want a working script that cleans up the March export so you can hand it to finance today.
>
> 1. **Goal** — get finance a clean dataset without doing the cleanup by hand each month.
> 2. **Right now** — fix the date parsing bug we just hit, then run it on the full file.
> 3. **Constraints** — Python only (said); output stays CSV, not Excel (inferred from your earlier example).
> 4. **Assumptions** — rows with missing amounts should be dropped, not zeroed (medium); this will be reused monthly, so it's worth making configurable (low).
> 5. **Open questions** — I don't know whether finance needs the raw columns kept alongside the cleaned ones.
> 6. **Next** — patch the date parser and rerun.
> 7. **Drift** — we started at "fix this one file" and moved toward a reusable tool after you mentioned April.
