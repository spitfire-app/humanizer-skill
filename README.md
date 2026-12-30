# Humanizer skill for Claude Code, Codex and Cursor

A skill that edits AI drafts so they read like a person wrote them. It is one Markdown file and works in every agent that reads skills.

Most lists of AI words still start with "delve". We counted 1.6 million words of blog writing by 18 AI models and compared them with 7.5 million words that people published before ChatGPT. None of the models wrote "delve" once. What they overuse now is "genuinely", "here's the part" and "I'm not going to pretend", so that is what this skill looks for.

[Read how we counted](https://spitfire.lol/blog/words-ai-uses-too-much), or [download the numbers](https://spitfire.lol/data/ai-words-2026.json).

## Install

For Claude Code, in all your projects:

```sh
mkdir -p ~/.claude/skills/humanizer
curl -fsSL https://raw.githubusercontent.com/spitfire-app/humanizer-skill/main/skills/humanizer/SKILL.md -o ~/.claude/skills/humanizer/SKILL.md
```

For another agent, put [`SKILL.md`](skills/humanizer/SKILL.md) in the folder where it keeps its skills.

Then ask: "Humanize this email."

## Before and after

> I'm thrilled to share that our new booking page is live! It isn't just an update, it's a game-changer. Here's the part nobody tells you: it's genuinely fast.

> The new booking page is live, and it's fast.

## What it can't do

- It doesn't promise to get past AI detectors. No tool can.
- It doesn't know how you write. It takes out what sounds like AI, and what's left is plain.
- It is made for English.

## If you want it to sound like you

[Spitfire](https://spitfire.lol) is our Mac app. It learns from things you wrote, such as your blog or old emails, and rewrites AI drafts in your style. Your agent can use it [through an MCP server](https://spitfire.lol/agents). The first three rewrites are free.

To check a text without installing anything, use the free [AI slop detector](https://spitfire.lol/ai-slop-detector). It runs in your browser.

## License

MIT. It covers this skill, and not the Spitfire app.
