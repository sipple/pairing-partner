# Pairing Partner

Pairing Partner is a learning-focused pairing workflow for AI coding harnesses, with OpenCode as its first implementation target. The agent acts as the **Driver**, while the engineer stays engaged as the **Navigator**: making decisions, examining tradeoffs, reviewing meaningful increments, and understanding not just what changed but why.

## Why

AI coding tools often optimize for completed tasks. For an engineer building experience, an answer delivered without the reasoning behind it can be a missed learning opportunity.

Pairing Partner instead aims to make the engineering process visible and participatory. It should help someone become better at approaching problems, evaluating designs, reading code, and verifying behavior—not merely help them accumulate generated code.

## Intended experience

- **Frame together:** clarify the problem, constraints, unknowns, and learning intent.
- **Reason with support:** invite the learner's thinking, then provide options, a recommendation, and tradeoffs without turning the session into a quiz.
- **Work in meaningful increments:** pause at decisions and learning opportunities, while batching routine edits rather than interrupting for every keystroke.
- **Inspect and verify together:** explain important code choices, examine the diff, and discuss what validation demonstrates.
- **Recap for transfer:** finish with what was learned and where the pattern may apply again; save a session note only when requested.

The long-term vision includes a persistent, learner-controlled profile that distinguishes general engineering experience from familiarity with a particular language, framework, domain, or practice. That is a later milestone rather than a prerequisite for the first working version.

## Architecture direction

The project is **portable-core, OpenCode-first**:

- A single harness-neutral pairing protocol will live in a portable [Agent Skills](https://agentskills.io/) core.
- A thin OpenCode integration will make the protocol reliably active; installing a skill and governing a session are separate concerns.
- Portable scenarios and a behavioral rubric will define parity across harnesses without requiring identical wording or capabilities.

Claude Code is the intended second validation target, and Codex is deferred. Skill-only consumption, native integrations, and optional managed capabilities may offer different guarantees. Whether skill-only distribution is a supported MVP experience or an experimental way to consume the core remains an open question.

Generators, shared hooks, plugins, and MCP-based persistence should be introduced only when demonstrated needs justify them.

## Project status

Pairing Partner is in the **design phase**. No skill, OpenCode agent, or plugin has been implemented yet.

Product and technical decisions are being developed in [GitHub Issues](https://github.com/sipple/pairing-partner/issues), with sequencing tracked in the public [Pairing Partner Project](https://github.com/users/sipple/projects/1).

Current design threads:

- [Core pairing protocol](https://github.com/sipple/pairing-partner/issues/1)
- [Portable core and OpenCode-first delivery](https://github.com/sipple/pairing-partner/issues/2)
- [Persistent learner profile](https://github.com/sipple/pairing-partner/issues/3)
- [Activation and learning-focused behavioral evaluation](https://github.com/sipple/pairing-partner/issues/4)

## License

[MIT](LICENSE)
