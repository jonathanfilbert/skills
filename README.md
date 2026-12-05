# skills

[![skills.sh](https://skills.sh/b/jonathanfilbert/skills)](https://skills.sh/jonathanfilbert/skills)

Personal [agent skills](https://skills.sh) by Jonathan Filbert.

## Install

Any agent, via [skills.sh](https://skills.sh):

```bash
npx skills add jonathanfilbert/skills
```

Claude Code, as a plugin marketplace:

```
/plugin marketplace add jonathanfilbert/skills
/plugin install asd-ste100 --marketplace jonathanfilbert/skills
/plugin install humanize-doc --marketplace jonathanfilbert/skills
/plugin install kartu-kredit-id --marketplace jonathanfilbert/skills
/plugin install subagent-first-orchestration --marketplace jonathanfilbert/skills
```

## Skills

| Skill | What it does |
| --- | --- |
| [`kartu-kredit-id`](skills/kartu-kredit-id/SKILL.md) | Indonesia-only credit card research: miles, points, cashback, devaluation checks, large one-off spends (e.g. wedding). Search-first, issuer sources over aggregators. |
| [`asd-ste100`](skills/asd-ste100/SKILL.md) | Answer in ASD-STE100 Simplified Technical English — short sentences, no filler, one meaning per word. Triggered by appending "explain in ASD-STE100". |
| [`humanize-doc`](skills/humanize-doc/SKILL.md) | Polish English technical docs and remove AI-sounding writing — empty phrasing, repetition, formulaic wording — while preserving meaning, facts, and technical content. |
| [`subagent-first-orchestration`](skills/subagent-first-orchestration/SKILL.md) | Decompose multi-part requests into independent workstreams, delegate to installed specialist subagents first, and reconcile the results into one answer. |

## Adding a skill

Create `skills/<name>/SKILL.md` with `name` (lowercase, hyphens) and `description` frontmatter. Scaffold with `npx skills init <name>`.

Then add a plugin entry for it to [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) (`"source": "./"`, `"skills": ["./skills/<name>"]`) and run `claude plugin validate ./`.
