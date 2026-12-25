---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, commit your work to the current branch.

Then call the Skill tool with "code-review" to review all commits made in this session. Commit any fixes on top.


## Muse runtime adaptation

- In Muse this skill is installed as `matt_implement` at `~/workspace/custom-skills/matt_implement/`; references beside this file resolve relative to that folder.
- When the original text says to call or invoke another Matt Pocock skill by name, read that sibling skill at `~/workspace/custom-skills/matt_<name_with_underscores>/SKILL.md` and follow it in the same task. For example, `grilling` is `matt_grilling` and `domain-modeling` is `matt_domain_modeling`.
- Treat slash names such as `/implement` as user invocation of this skill. Do not create issues, tickets, pull requests, labels, or tracker changes unless the user authorized that external action for the current task.
- Source: https://github.com/mattpocock/skills at commit 688f28b1fffc493a91d0d92f4a41ec1a8a853194, path `skills/engineering/implement/`.
