# /filter-content — Claude Code Skill

A content triage skill for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that classifies articles, threads, videos, and guides into actionable categories — separating signal from noise.

Feed it any content and it returns a structured triage report telling you exactly what's worth building, what's worth saving, and what's fluff.

## What it does

Every distinct idea in the content gets one label:

| Label | Meaning |
|-------|---------|
| **Build a skill** | Repeatable process with clear inputs/outputs → worth automating |
| **Extend existing skill** | Adds value to something you already have |
| **Business process** | A workflow or playbook to adopt (not an AI skill) |
| **Thinking framework** | Mental model worth keeping, but not automatable |
| **Data point** | Stat or benchmark worth remembering |
| **Marketing fluff** | Vague advice, hype, or engagement bait |
| **Already covered** | You already have this |

The output is a formatted triage report with tables and prioritized next steps.

## Install

```bash
# Clone to your Claude Code skills directory
git clone https://github.com/SwagMeisterBB/filter-content-skill.git ~/.claude/skills/filter-content
```

## Usage

```
/filter-content https://example.com/some-article
/filter-content [paste content here]
```

## Example output

```
### Content Triage: "10 AI Automation Strategies for Agencies"

Author: Jane Smith | Credibility: Practitioner
Overall Signal-to-Noise Ratio: 40% useful
Relevance: Medium — 3 actionable techniques, rest is generic advice

#### Actionable — New Skills to Build
| Idea | Skill Name | What It Does | Input → Output | Why It's Worth Building |
|------|-----------|-------------|----------------|------------------------|
| Proposal scoring rubric | /score-proposal | Scores inbound leads against ICP fit | Lead description → Score + reasoning | Saves 15 min per lead qualification |

#### Marketing Fluff — Skip
| Claim | Why It's Fluff |
|-------|---------------|
| "AI will replace all agencies" | No specifics, no timeline, pure hype |
```

## Customization

This skill works out of the box, but gets more powerful when you customize it:

- **Add your existing skill inventory** to Step 2 so it can flag overlap with tools you already have
- **Add output destinations** (Notion pages, docs, etc.) to Step 4 so triaged items route to the right place
- **Add your business context** to Step 1 so relevance scoring reflects your actual work

## License

MIT
