---
name: grill-with-docs
description: A relentless interview to sharpen a plan or design, which also creates docs (ADR's and glossary) as we go.
disable-model-invocation: true
---

Call the Skill tool twice, for "grilling" and "domain-modeling".


## Muse runtime adaptation

- In Muse this skill is installed as `matt_grill_with_docs` at `~/workspace/custom-skills/matt_grill_with_docs/`; references beside this file resolve relative to that folder.
- When the original text says to call or invoke another Matt Pocock skill by name, read that sibling skill at `~/workspace/custom-skills/matt_<name_with_underscores>/SKILL.md` and follow it in the same task. For example, `grilling` is `matt_grilling` and `domain-modeling` is `matt_domain_modeling`.
- Treat slash names such as `/grill-with-docs` as user invocation of this skill. Do not create issues, tickets, pull requests, labels, or tracker changes unless the user authorized that external action for the current task.
- Source: https://github.com/mattpocock/skills at commit 688f28b1fffc493a91d0d92f4a41ec1a8a853194, path `skills/engineering/grill-with-docs/`.
