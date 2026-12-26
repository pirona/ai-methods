# AI Methods — a reusable way to work with Claude Code

A generic template and method to get consistent results from Claude Code, whatever you build. Nothing here depends
on a given job, language or infrastructure: copy it, fill in the blanks, delete what you do not need.

*Last revised: 2026-12-26.*

## What is in the repository

| File | Content |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | The template: your context, general rules, security, documentation, working method, memory |
| [`modules/`](modules/) | Optional, stack-specific rules: reverse proxy, self-hosting, Git mirrors and CI, mobile, images, design, blog |
| [`APPENDIX-skills.md`](APPENDIX-skills.md) | How to write, share, vet and pin skills, with five examples |

## Quick start

1. Get the files:

   ```bash
   git clone https://github.com/pirona/ai-methods
   ```

2. Copy `CLAUDE.md` to the root of your project, or to `~/.claude/CLAUDE.md` for every project. **If you already have
   one, merge by hand: copying would overwrite it.**
3. Fill in sections 1 and 2, the `<placeholders>` and the lines marked *(preference)*. Delete what does not apply.
4. Copy the modules you need into a `modules/` folder next to it, and remove the other rows from section 10.
5. Start a new session and ask: *"Which rules do you have, and what is still a placeholder?"* The answer shows whether
   the file is loaded and what is left to fill in.

Start small. Five rules you care about work better than a long file copied without reading it.

---

## The method

### 1. `CLAUDE.md` is a persistent contract

It is loaded in every session, so you never explain your context twice. Put in it who you are, your environment, your
hard constraints and your numbered rules. Add a rule whenever a real incident teaches one; remove those that no
longer serve. Keep it short: it uses context in every session.

### 2. Memory is versioned

Claude Code keeps a local memory per machine. For anything that matters, use a Git repository instead: a short
`CLAUDE.md` with one index line per project, one file per project loaded on demand, and one file for the rules that
apply everywhere. Any workstation then resumes the work with a `git pull`. Details: `CLAUDE.md`, section 9.

### 3. Rules are explicit and numbered

"Be careful with deletions" is open to interpretation. "Never delete anything without explicit approval" is not.
Write imperative statements, and say what to do instead.

### 4. Short instructions, tight loop

```
Instruction → plan → approval → one step → observed result → correct or confirm → next step
```

Give one task at a time, ask "what are the options?" when you hesitate, and correct as soon as something is off.

### 5. Plan before long work

For anything non-trivial, the assistant reviews what exists, restates the goal, proposes a plan and waits. Changing
direction costs one sentence at that point, and hours later on. Thinking aloud is not a request to implement: the
assistant asks before turning an example into code.

### 6. Safety comes from rules, not from luck

- **Never kill, never delete without approval**, including objects the assistant created itself.
- **A written procedure is a verified procedure**: checked on the real system, or labeled "not verified".
- **"It works" is not a test**: look for a trace before merging.
- **Feature pull requests are reviewed before merge**: correctness, security, interactions with what exists.

### 7. Security and documentation start on day one

Least privilege, secrets management and a threat model are part of the first proposal, not of a later pass.
Documentation explains what and why, and changes in the same commit as the code.

### 8. A bug is fixed when it no longer happens

A plausible fix that builds is still a hypothesis. Reproduce the exact scenario, apply the fix, and watch the bug
disappear in real conditions. For mobile apps, see [`modules/mobile-testing.md`](modules/mobile-testing.md).

### 9. Repeated procedures become skills

If you explain the same sequence twice, write it once as a skill: a short file loaded only when it is relevant. Skills
and plugins written by others are useful too, on two conditions: **read them, then pin them** to a version, and let
**`CLAUDE.md` arbitrate** when two of them cover the same ground. Details: [`APPENDIX-skills.md`](APPENDIX-skills.md).

---

## Summary

| Practice | Why it works |
|---|---|
| Detailed but short `CLAUDE.md` | No repetition, constraints always present |
| Memory versioned in Git, split per project | Work resumes on any machine |
| Explicit numbered rules | Nothing to interpret |
| Plan, approval, one step at a time | Errors are caught early |
| No deletion without approval | Destructive mistakes are avoided |
| Security and documentation from day one | Nothing to retrofit |
| Reproduce before declaring a fix | Finds causes that a code review misses |
| Skills, pinned and arbitrated | Procedures are followed the same way every time |

## Contributing

Suggestions and corrections are welcome through issues and pull requests. Please keep contributions generic: no real
host names, addresses, names or secrets.

## License

[CC BY 4.0](LICENSE): reuse and adapt it freely, as long as you credit **billisdead** and link back to this repository.

If this saved you some time, you can buy me a coffee on [Ko-fi](https://ko-fi.com/billisdead).
