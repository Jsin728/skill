---
name: research
description: Investigate a question against high-trust primary sources and capture the findings as a Markdown file in the repo. Use when the user wants a topic researched, docs or API facts gathered, or reading legwork delegated to a background agent.
---

Spin up a **background agent** to do the research, so you keep working while it reads. Start it with a fresh context window.

Its job:

1. Investigate the question against **primary sources** (official docs, source code, specs, first-party APIs), not a secondary write-up of them. Follow every claim back to the source that owns it.
2. Write the findings to a single Markdown file, citing each claim's source.
3. Save it where the repo already keeps such notes; match the existing convention, and if there is none, put it somewhere sensible and say where.


## Muse runtime adaptation

- In Muse this skill is installed as `matt_research` at `~/workspace/custom-skills/matt_research/`; references beside this file resolve relative to that folder.
- When the original text says to call or invoke another Matt Pocock skill by name, read that sibling skill at `~/workspace/custom-skills/matt_<name_with_underscores>/SKILL.md` and follow it in the same task. For example, `grilling` is `matt_grilling` and `domain-modeling` is `matt_domain_modeling`.
- Treat slash names such as `/research` as user invocation of this skill. Do not create issues, tickets, pull requests, labels, or tracker changes unless the user authorized that external action for the current task.
- Source: https://github.com/mattpocock/skills at commit 688f28b1fffc493a91d0d92f4a41ec1a8a853194, path `skills/engineering/research/`.
