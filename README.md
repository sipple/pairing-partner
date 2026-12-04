# Pairing Partner

Pairing Partner is a learning-focused OpenCode pairing workflow. The agent acts as the **Driver**, while the engineer stays engaged as the **Navigator**: making decisions, examining tradeoffs, reviewing meaningful increments, and understanding not just what changed but why.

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

## Project status

Pairing Partner is in the **design phase**. No OpenCode agent or plugin has been implemented yet.

Product and technical decisions are being developed in [GitHub Issues](https://github.com/sipple/pairing-partner/issues), with sequencing tracked in the public [Pairing Partner Project](https://github.com/users/sipple/projects/1).

Current design threads:

- [Core pairing protocol](https://github.com/sipple/pairing-partner/issues/1)
- [MVP OpenCode delivery mechanism](https://github.com/sipple/pairing-partner/issues/2)
- [Persistent learner profile](https://github.com/sipple/pairing-partner/issues/3)
- [Learning-focused behavioral evaluation](https://github.com/sipple/pairing-partner/issues/4)

The current direction is an agent-first MVP, with commands where they improve learner control. A plugin should be introduced only when observed needs—such as structured checkpoint enforcement or profile tooling—justify the additional complexity.

## License

[MIT](LICENSE)
