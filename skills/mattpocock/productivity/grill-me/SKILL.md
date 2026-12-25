---
name: grill-me
description: A relentless interview to sharpen a plan or design.
disable-model-invocation: true
---

Call the Skill tool with "grilling".


## Muse runtime adaptation

- In Muse this skill is installed as `matt_grill_me` at `~/workspace/custom-skills/matt_grill_me/`; references beside this file resolve relative to that folder.
- When the original text says to call or invoke another Matt Pocock skill by name, read that sibling skill at `~/workspace/custom-skills/matt_<name_with_underscores>/SKILL.md` and follow it in the same task. For example, `grilling` is `matt_grilling` and `domain-modeling` is `matt_domain_modeling`.
- Treat slash names such as `/grill-me` as user invocation of this skill. Do not create issues, tickets, pull requests, labels, or tracker changes unless the user authorized that external action for the current task.
- Source: https://github.com/mattpocock/skills at commit 688f28b1fffc493a91d0d92f4a41ec1a8a853194, path `skills/productivity/grill-me/`.
