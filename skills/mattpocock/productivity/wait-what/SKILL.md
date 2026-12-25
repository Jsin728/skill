---
name: wait-what
description: "Stop. That last message did not land: re-pitch it."
disable-model-invocation: true
---

Wait, I don't understand where you've got to here. Re-pitch that: give me a little bit of context, talk in ASD-STE100 Simplified Technical English, and use the ubiquitous language from `GLOSSARY.md` (follow `GLOSSARY-MAP.md` to the right one if the repo has more than one).


## Muse runtime adaptation

- In Muse this skill is installed as `matt_wait_what` at `~/workspace/custom-skills/matt_wait_what/`; references beside this file resolve relative to that folder.
- When the original text says to call or invoke another Matt Pocock skill by name, read that sibling skill at `~/workspace/custom-skills/matt_<name_with_underscores>/SKILL.md` and follow it in the same task. For example, `grilling` is `matt_grilling` and `domain-modeling` is `matt_domain_modeling`.
- Treat slash names such as `/wait-what` as user invocation of this skill. Do not create issues, tickets, pull requests, labels, or tracker changes unless the user authorized that external action for the current task.
- Source: https://github.com/mattpocock/skills at commit 688f28b1fffc493a91d0d92f4a41ec1a8a853194, path `skills/productivity/wait-what/`.
