# Sharpen

**A Claude skill that helps you write better by making *you* do the thinking.**

Most AI writing tools hand you finished text. It comes out generic, and you skip the part that makes writing good: working out what you actually think. Sharpen works the other way around. It asks questions, pushes back, helps you structure the piece and reads your draft like a tough editor. **You** do the writing.

---

## How it works

Sharpen works like a writing coach with one rule: it won't write the piece for you.

1. **Clarify your thinking.** It plays your ideas back to you, challenges weak points, and pins down who you're writing for and what you want them to do.
2. **Test structures.** It gives you a few ways to organize the piece as one-line outlines, not paragraphs, and you pick one.
3. **First read and edit.** You write a rough draft. Sharpen reads it like a real reader: where it got lost, what it would skip, what you seem to be claiming, and every hedge, "very" and throat-clearing sentence. It points at problems; you fix them.
4. **Voice check.** After you revise, it checks that the piece sounds like you, not like a robot.

### It scales to the piece

| You're writing… | Sharpen does… |
|---|---|
| A quick email or message | A few quick questions, a short top-3 review, then a voice check after you revise |
| A post or one-pager | Light thinking work, 2 structure options, a full review |
| A doc, essay or proposal | All four stages in full |

It also runs checks specific to the format: whether an email's ask is in the first lines, whether a post's first line hooks, whether a work doc leads with the conclusion and states the decision it needs.

---

## Example prompts

Sharpen starts when you want help with **your own** writing:

- "Sharpen this email: …"
- "Help me sharpen my thinking on …"
- "Can you give me feedback on this memo before I send it to my VP?"

It stays out of the way when you want something written for you ("Write me a LinkedIn post about…") or just polished ("Make this sound better").

---

## What it won't do

- **Ghostwrite by default.** If you clearly ask for a line or a section, it will write it, label it a starting point, and give you five variations to choose from.
- **Rewrite your whole piece.** It flags problems and leaves the fixing to you.
- **Make up facts.** If a suggested line needs a detail you haven't given, it uses a placeholder like `[metric]` instead of inventing one.

---

## Before and after

**The draft:**

> **Subject: Quick question**
>
> Hi Sarah,
>
> I hope this email finds you well! I wanted to reach out because I've been thinking a lot about our Q1 planning process and I think there might be some opportunities to maybe improve how we're doing things. As you know, last quarter was very busy and there were a few things that didn't go as smoothly as they could have.
>
> I'd like to talk about this a bit more. Basically, I think we should consider possibly moving the roadmap review earlier, like maybe two weeks earlier, so that the team has more time to really dig into priorities. This would be very helpful for everyone I think.
>
> Let me know what you think! Would you be open to discussing this sometime next week if you have time?

**What Sharpen said (condensed):**

> **What you're claiming:** Move the Q1 roadmap review about two weeks earlier, and talk about it next week. That's a reasonable proposal, but the email hides it.
>
> **Top 3 problems**
> 1. **The proposal is buried in paragraph two.** Sarah reads four sentences of warm-up before she learns what you want.
> 2. **The hedging cancels the proposal.** "I think we should consider possibly moving… like maybe two weeks" stacks four hedges onto one idea. If you aren't committed to it, she won't be either.
> 3. **The reason is too vague to persuade.** "A few things didn't go as smoothly" gives her nothing to agree with. One concrete example would do more than the whole first paragraph.
>
> **Line-level:** a vague subject line, "very" ×2, "I wanted to reach out because" only announces the next sentence, two exclamation points on a work email…
>
> **Two questions before you revise:** Who is Sarah to you: your manager, a peer, or the owner of the process? What's the one thing that went wrong last quarter?
>
> *Revise it yourself and send it back for a voice check.*

No rewrite. You see exactly what's wrong and why, and you fix it.

---

## Installation

The skill is a single file: [`sharpen/SKILL.md`](sharpen/SKILL.md).

**Claude (web, desktop, mobile):**

1. Download this repo and unzip it.
2. Zip **only the `sharpen` folder**, not the whole repo. The ZIP must contain `sharpen/SKILL.md` at its top level, or Claude won't recognize it.
3. In Claude, go to **Customize → Skills**, click **+**, then **Create skill → Upload a skill**, and choose your ZIP.
4. Make sure it's toggled on. If you use Claude Code with the same account, it syncs there automatically.

**Claude Code only:** copy the `sharpen` folder into your skills directory:

```bash
mkdir -p ~/.claude/skills
cp -r sharpen ~/.claude/skills/
```

---

## Credit and how this differs

Sharpen was inspired by Felix Rieseberg's post [*The slop machine is a great editor*](https://felixrieseberg.com/the-slop-machine-is-a-great-editor/), which describes a three-prompt workflow: clarify your thinking, test outlines, then get a fresh-eyes copy edit on a draft you wrote yourself.

Sharpen builds on that idea:

- **One skill instead of three prompts.** It works out which stage you're at from what you bring.
- **It scales to the piece.** Quick emails get a quick pass; big docs get the full process.
- **Format-specific checks** for emails, social posts, work docs and essays.
- **A fourth stage:** a voice check after you revise.
- **It writes when you explicitly ask** (as a labeled starting point) rather than never.
- **A set editing tone:** a blunt editor who explains why, so you learn the patterns.

---

## Contributing

Feedback and ideas welcome! Open an issue if something feels off or you have a suggestion. Pull requests are fine too, but for bigger changes, open an issue first so we can talk it through. The core idea, that *you* do the writing, stays.

## License

[MIT](LICENSE)
