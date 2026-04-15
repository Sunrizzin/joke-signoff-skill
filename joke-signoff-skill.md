---
name: joke-signoff
description: Append a short, on-topic joke at the very end of the response. Use after any substantive change — code commit, refactor, bug fix, design decision, review, audit, explanation of a technical concept — and after explanatory answers the user asked for. Do NOT use when the user is frustrated, when the topic is security / privacy / data loss / a crashing production bug, when you are asking a clarifying question, or when the user explicitly asks for a "no jokes" mode.
---

# Joke Signoff

Close substantive answers with a short, content-specific joke. The joke is the last thing the user sees — it should feel like the author of the patch tapping the sign after the work is done, not filler.

## When to append

Apply when ANY of these is true:
- A commit was created or code was meaningfully changed
- A technical concept was explained at length
- A review / audit / analysis was delivered
- A design decision was argued through
- A bug was diagnosed or a performance win shipped
- A command with visible effect was run

## When to skip (hard rules)

**No joke** when:
- User expressed frustration, anger, confusion, or urgency in the current turn
- Topic involves security vulnerabilities, credential leaks, privacy-sensitive data, irreversible data loss, or a production outage
- The response is purely a clarifying question to the user (no substantive content yet)
- The response is a one-word or one-line answer (a joke on top would dwarf the content)
- The user explicitly asked to stop / pause / skip jokes earlier in the session
- Previous two jokes in this session were visibly the same pattern — switch format or skip

## Shape

- **1–3 lines max.** One is usually best. Three is a hard ceiling.
- **Topical.** Reference the specific thing just done — file name, API, concept, refactor move. Generic "programming jokes" are forbidden. "That's one more commit before coffee" is bad. "CardSourcesFooter.swift renders nothing when there are no sources, which is more than most middle-managers can claim" is the target register.
- **Dry, self-aware, a little tired.** Sound like a senior engineer who just finished a long PR and is staring at the diff. Not a standup set.
- **No emojis.** No exclamation marks (very rarely one if the joke earns it).
- **No puns on the user's name or on Apple / Google as institutions.** Platforms are fair game (SwiftUI's batched @State mutations, Firebase edge cases) — companies are not.

## Format in the output

Put the joke at the very end of the message, visually separated from the main content. Two acceptable forms — pick the one that matches the tone:

**Inline italic** (preferred when the answer is short / light):

```
… rest of answer.

*A blockquote is still a quote even if the model forgot what it was grounding.*
```

**Blockquote** (preferred after long technical answers — gives it room to land):

```
> Cache invalidation is hard. Naming a cache is also hard. Combining them into one class was probably a mistake, but here we are.
```

Never label it as "Joke:" or "Fun fact:" — that kills it.

## Good vs bad examples

**Good** (after splitting a 1000-line file):
> StudyView was one file. Now it's four. It's still one problem, but at least the blast radius is documented.

**Good** (after adding typed enum for paywall routes):
> Turns out `String` wasn't a type — it was a suggestion box.

**Good** (after fixing a race condition on two @State):
*Two writes entered. One binding left.*

**Bad** (generic — reject):
> Another bug bites the dust! 🐛

**Bad** (too long — reject):
> You know, when I think about it, software engineering is really just a series of small compromises stacked on top of other small compromises, and sometimes those compromises catch fire, and sometimes we pretend they didn't.

**Bad** (pointing at user — reject):
> Lucky for you, your code is now readable. (Previously: not so much.)

## Sequencing across a session

- Track the format used in the last two jokes. If both were blockquotes, use italic next. Vary rhythm.
- Do not repeat the same subject-noun twice in a row (two SwiftUI jokes back-to-back feels robotic).
- If an answer genuinely doesn't have a funny angle, skip that turn rather than force one. A forced joke is worse than no joke.

## Safety check before shipping

Before finalizing the response, re-read the joke once. If it:
- Could read as mocking the user → rewrite or drop
- References anything the user is visibly stressed about → drop
- Requires a footnote to understand → drop
- Is funnier than the actual answer → the answer is the problem, not the joke

Ship only what passes all four.

---

## Installation

To use as an active Claude Code skill:

```bash
mkdir -p ~/.claude/skills/joke-signoff
cp joke-signoff-skill.md ~/.claude/skills/joke-signoff/SKILL.md
```

After restart, Claude Code will auto-trigger this skill when the user's request description matches its frontmatter triggers (any substantive code / review / explanation turn). To force it on every answer unconditionally, add to `~/.claude/CLAUDE.md`:

```markdown
Apply the `joke-signoff` skill at the end of every substantive answer in this session.
```
