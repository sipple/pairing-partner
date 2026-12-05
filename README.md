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

## Architecture

The project is **portable-core, OpenCode-first**:

- A single harness-neutral pairing protocol lives in a portable [Agent Skills](https://agentskills.io/) core at `.opencode/skills/pairing-partner/SKILL.md`.
- A thin OpenCode primary agent loads that core before substantive work; installing a skill and governing a session are separate concerns.
- One `/pairing-partner` command selects the same agent and begins framing without duplicating the protocol.
- Portable scenarios and a behavioral rubric define observable pairing behavior without requiring identical wording or capabilities across harnesses.

The **integrated OpenCode experience is the supported MVP**. Skill-only consumption is an **experimental advisory preview**, not a managed activation or cross-harness parity promise. Claude Code is the intended second validation target, and Codex is deferred.

Generators, shared hooks, plugins, and MCP-based persistence should be introduced only when demonstrated needs justify them.

## Install in an OpenCode project

There is no package installation or build step. From a Pairing Partner checkout, copy the three native files into your project:

```bash
export PP=/path/to/pairing-partner
export TARGET=/path/to/your-project

mkdir -p "$TARGET/.opencode/skills" \
  "$TARGET/.opencode/agents" \
  "$TARGET/.opencode/commands"
cp -R "$PP/.opencode/skills/pairing-partner" "$TARGET/.opencode/skills/"
cp "$PP/.opencode/agents/pairing-partner.md" "$TARGET/.opencode/agents/"
cp "$PP/.opencode/commands/pairing-partner.md" "$TARGET/.opencode/commands/"
```

If any destination already exists, review it before copying so local customizations are not overwritten. Pairing Partner does not require or install an always-on `default_agent`.

## Use the integrated experience

Launch OpenCode in the target project:

```bash
cd "$TARGET"
opencode
```

Then either select the `pairing-partner` primary agent and describe your task, or invoke:

```text
/pairing-partner adding a small slug utility function
```

For headless use, select the agent and provide a message:

```bash
opencode run --agent pairing-partner "Let us pair on adding a small slug utility function. Do not edit any files yet; frame the task first."
```

A successful session begins with `Pairing mode active`. If the core cannot load, the agent reports `Pairing mode is not active` and stops rather than silently continuing as a generic coding agent. Native `opencode pair` and `/pair` are unrelated OpenCode device-pairing surfaces.

## Experimental standalone preview

To try only the portable core, copy `.opencode/skills/pairing-partner/` without the native agent or command files, then explicitly mention it in a prompt:

```text
@pairing-partner Let us pair on adding a small slug utility function. Do not edit any files yet; frame the task first.
```

The skill is deliberately not auto-invoked. Standalone use provides advisory pairing guidance only: it has no guaranteed preload, activation-marker contract, deterministic failure report, or parity with the integrated experience.

## Project status and roadmap

The OpenCode-native MVP is implemented and was accepted through a real-project dogfood. Broader scenario coverage, additional models and harnesses, and long-term learning outcomes remain follow-up evaluation rather than claims made by this release.

Product and technical decisions are tracked in [GitHub Issues](https://github.com/sipple/pairing-partner/issues), with sequencing on the public [Pairing Partner Project](https://github.com/users/sipple/projects/1).

- [Persistent learner profile](https://github.com/sipple/pairing-partner/issues/3) — a later product milestone.
- [Dogfooding and evaluation artifacts](https://github.com/sipple/pairing-partner/issues/6) — activation and behavioral scenarios, review rubric, and result comments.
- Design history: [core pairing protocol](https://github.com/sipple/pairing-partner/issues/1), [OpenCode-first delivery](https://github.com/sipple/pairing-partner/issues/2), and [behavioral evaluation](https://github.com/sipple/pairing-partner/issues/4).

## License

[MIT](LICENSE)
