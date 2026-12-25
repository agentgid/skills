# AgentGid Skills

**Find an Agent Skill for your task, see what is in it, and install it or use it once.**

![Example. You ask: what is in vercel-react-best-practices? Your agent answers from the AgentGid catalog. Publisher: vercel-labs, the official pack of Vercel. Same name: in 9 other packs, this one has the most installs. Similar text: in 6 other packs, nearly word for word. Keys: none named in its files. Addresses: none in its commands. Scripts: none. Size: 1,702 tokens. License: MIT. Read on December 24, 2026 at commit 18e8440. Then it asks: shall I install it in this project?](assets/check.svg)

*Example: a popular skill, checked before installing. AgentGid is not affiliated with Vercel.*

```bash
npx skills add agentgid/skills
```

[Claude Code](#claude-code) · [Codex](#codex) · [Cursor and others](#cursor-and-other-agents) · [Without installing](#without-installing-anything)

Two text files for your agent: no scripts, no account, no API key. They read the [AgentGid](https://agentgid.com/agent-skill/) catalog of more than 1,300 skill packs.

## Try it

Ask your agent in plain words:

```text
Find a skill for Playwright tests that needs no API key.
```

```text
I'm about to run `npx skills add mattpocock/skills --skill grill-me`. What is in it?
```

```text
Use some good skill to write release notes here, just this once. Don't install anything.
```

```text
Review the skills I already have installed.
```

```text
Which SEO skills are the most installed right now?
```

## The two skills

| Skill | What your agent does with it |
|---|---|
| [`agentgid`](skills/agentgid/SKILL.md) | **Finds.** Searches the catalog, names one pick and at most two alternatives with license, price and link, and says what was not checked. Ask for a top list and you get up to ten. Covers skills, MCP servers, libraries, APIs and free assets |
| [`agentgid-check-skill`](skills/agentgid-check-skill/SKILL.md) | **Checks.** Looks up who publishes a skill and who else has the same name or text, reads the skill's own files, reports the keys, network addresses and scripts they name |

Your agent installs, updates or removes nothing until you say yes.

## Use a skill once

You can use a published skill for one task and install nothing. Name the skill, or let your agent find one. The two skills tell it to:

1. Check the skill, then read its files from GitHub at the commit that was checked, in a temporary folder.
2. Do your task by it, and ask you before it runs the skill's scripts, installs a package, uses a key, commits or deletes anything. Your words and your project's rules come first.
3. Leave out a step that changes settings, sends your files somewhere or hides something from you, and show you that line.
4. Delete the folder and say what came from the skill. The end of a real answer:

```text
Used once, not installed: phuryn/pm-skills@release-notes at commit 9af7bfd (MIT). Its files name: no key, no address in its commands, no scripts.
From the skill: the grouping by type of change, the short plain-language entries and the "Action required" line.
Keep it: npx skills add phuryn/pm-skills --skill release-notes   About it: https://agentgid.com/skills/phuryn/pm-skills/
```

## Why check first

A name on a list does not tell you that the repository is still there. On December 22, 2026 we ran 80 short searches on [skills.sh](https://skills.sh), a public directory of skills, and looked at the first five results of each (a few searches had fewer): 53 of the 391 rows pointed to a repository that answered 404 on GitHub.

## Installation

`npx skills` is Vercel's open-source [`skills`](https://github.com/vercel-labs/skills) command and needs Node.js. Pick one way per agent, or you get every skill twice.

### Claude Code

```bash
npx skills add agentgid/skills --agent claude-code
```

Or as a plugin:

```text
/plugin marketplace add agentgid/skills
/plugin install agentgid-skills@agentgid-skills
```

For the whole catalog, use the plugin from our site instead of this one. It has the AgentGid MCP server, `agentgid-check-skill` and six more skills, such as one that picks a stack and one that looks up known issues:

```text
/plugin marketplace add https://agentgid.com/claude/marketplace.json
/plugin install agentgid@agentgid
```

### Codex

```bash
npx skills add agentgid/skills --agent codex
```

Or as a plugin:

```bash
codex plugin marketplace add agentgid/skills
codex plugin add agentgid-skills@agentgid-skills
```

### Cursor and other agents

```bash
npx skills add agentgid/skills --agent cursor
```

Leave out `--agent` to choose from the [list of supported agents](https://github.com/vercel-labs/skills/blob/main/docs/agents.md). Add `--global` to install for all your projects, or `--skill agentgid-check-skill` for the checking skill only.

To remove both: `npx skills remove agentgid agentgid-check-skill`.

### Without installing anything

The same data is open over HTTPS, as Markdown:

```bash
curl "https://agentgid.com/app/api/skills.md?q=playwright&no_keys=1"
curl "https://agentgid.com/app/api/skills.md?check=obra/superpowers@using-superpowers"
```

## What leaves your machine

- To `agentgid.com`: a short English search phrase with filters such as agent, license and size, or a list of public `owner/repo@skill` names. When you review installed skills, the commit from your lock file goes with the name.
- To GitHub: requests for public repositories and files when your agent finds, checks or uses a skill.
- To npm and skills.sh: only for the wider search, `npx skills find`. Your agent asks before it runs this the first time, unless you asked for it yourself.

Both skills tell your agent to keep secrets, private code and private repository names out of these requests.

Installing is separate: `npx` downloads the `skills` command from npm, and that command reports installs to skills.sh without personal data. `DISABLE_TELEMETRY=1` [turns the report off](https://skills.sh/docs/cli).

## Limits

- This is not a security audit, and it never calls a skill safe or dangerous. A program reads public files and lists what they name, so it can miss things. A skill whose files we have not read is marked that way.
- The catalog does not have every skill. skills.sh lists far more small ones. When nothing in the catalog fits, your agent offers to search there.
- It does not promise better code. It helps you choose a skill and see what is inside.

## Something wrong?

[Open an issue](https://github.com/agentgid/skills/issues/new/choose) if a fact about your skill is out of date or your pack is missing. You can also write through [the contact page](https://agentgid.com/contact/).

[Changelog](CHANGELOG.md) · [MIT license](LICENSE)
