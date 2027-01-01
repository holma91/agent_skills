# Agent skills

Each skill is a directory containing a `SKILL.md` file with instructions for the
agent.

## Skills

- **direct-tutor** — turns an LLM into a strict personal tutor that teaches a topic of
  your choice by direct instruction: a diagnostic, a skill map with levels 0-5, short
  explanations at your own pace, problems to solve, and a final assessment.

## How to use

With a coding agent that supports the common `SKILL.md` format, copy the skill
directory into your agent's skills folder, then ask the agent to use it
("teach me X step by step").

With a plain chatbot, paste the body of the skill's `SKILL.md` into the chat
(or into a custom/system prompt), followed by what you want to learn.

## Credit

`direct-tutor` is adapted from Jane Street's
[socratic-tutor](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor),
which teaches by asking questions. The structure of the session is theirs; the
teaching loop and the evaluation rules are changed to direct instruction. Jane Street
is not involved in this version. Both are under the MIT license.
