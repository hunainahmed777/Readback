<p align="center">
  <img src="assets/logo.png" width="144" height="144" alt="Readback logo">
</p>

# Readback

I wanted my AI to tell me what it thought I meant before it got halfway through the wrong task. That’s what Readback does.

Say you’re getting ready for a presentation.

> **You** Help me get this ready for Friday. I have to talk through it, and the slides are a mess.
>
> **Assistant** You want to be ready to present on Friday. Should I focus on the slides, what you’ll say, or both?
>
> **You** Just what I’ll say. I can’t change the slides.

That last sentence saves a whole slide redesign. The assistant can get on with the speaker notes.

## Try it in any chat

Paste this above your request to try the idea without installing anything.

> Before you start, tell me in your own words what you think I want. Mention what needs to stay the same. If there’s a choice that would change the result, ask me about it. Then wait for my reply.

## Install the skill

With the skills CLI, run this in your terminal.

```bash
npx skills add hunainahmed777/Readback --skill readback
```

Prefer a manual install? [Download the ZIP](https://github.com/hunainahmed777/Readback/archive/refs/heads/main.zip) and unzip it. Copy the inner [`readback`](readback/) folder, including `SKILL.md`, to the location for your assistant.

| Assistant | Where the file should end up | How to call it |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/readback/SKILL.md` | `$readback` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/readback/SKILL.md` | `/readback` |

Start a new chat and put the command before your request. Try “Make this email friendlier, but keep the Friday deadline.”

## When does it wait?

Call Readback by name and it’ll usually pause for your reply. If you’d like it to keep going, say “Tell me what you understood, then go ahead.”

When the assistant picks up the skill on its own, a simple typo fix can go straight through. If you say “yes, but…” it should apply the correction and keep the parts you already agreed on.

You can read the [full instructions](readback/SKILL.md) in a couple of minutes. They guide the assistant’s replies. They can’t enforce a pause or block an action on their own.

## From a rough request to a finished draft

Once you’ve agreed on what to write, [Humanizer 3.0](https://github.com/hunainahmed777/Humanizer-3.0#try-it-in-any-chat) can help with the wording. For the presentation above, try this on a page of speaker notes.

> Make this easier to say out loud. Keep the figures exactly as written and leave my opening joke alone.

## Found a misunderstanding?

[Open an issue](https://github.com/hunainahmed777/Readback/issues) with what you asked, what the assistant understood and what you meant. Please remove any private details first.
