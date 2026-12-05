# Pairing Partner dogfooding guide

**Draft — real-project validation pending.** The portable core, OpenCode agent, and `/pair` command are implemented. Activation has passed an isolated headless smoke test and an interactive `/pair` check. Full behavioral evaluation still needs a real project with existing source and tests.

## Choose the experience

- **Supported integrated OpenCode experience:** the portable skill, primary agent, and `/pair` command. This is the main dogfood path.
- **Experimental standalone preview:** only the portable skill, explicitly invoked with `@pairing-partner`. It provides advisory guidance without the integrated activation contract, visible markers, or managed capabilities. Do not expect parity between these experiences.

Pairing Partner is a peer Driver/Navigator workflow, not an instructor or an always-on default agent. It has no persistent learner profile, plugin-managed state, hooks, or cross-harness implementation.

## 1. Prepare a real project

Choose a real project with existing source files and a way to run relevant checks. Create a disposable branch or worktree so the test files and agent-produced changes stay isolated from your normal work.

Do not run the dogfood against uncommitted work you cannot afford to lose. Pairing Partner uses the harness's normal permissions; do not use `--auto`, weaken existing rules, or install packages solely to make a scenario pass.

The commands below are examples for macOS/Linux. Run them from your Pairing Partner checkout and replace `/path/to/real-project` with the target worktree:

```bash
PP="$PWD"
TARGET=/path/to/real-project
```

Before copying, check for collisions. If any of these paths already exists, stop and choose another setup rather than overwriting it:

```text
.agents/skills/pairing-partner
.opencode/agents/pairing-partner.md
.opencode/commands/pair.md
```

## 2. Try the integrated OpenCode experience

From the Pairing Partner checkout:

```bash
mkdir -p "$TARGET/.agents/skills" "$TARGET/.opencode/agents" "$TARGET/.opencode/commands"
cp -R "$PP/.agents/skills/pairing-partner" "$TARGET/.agents/skills/"
cp "$PP/.opencode/agents/pairing-partner.md" "$TARGET/.opencode/agents/"
cp "$PP/.opencode/commands/pair.md" "$TARGET/.opencode/commands/"
```

Launch OpenCode in the target project:

```bash
cd "$TARGET"
opencode
```

Start with either:

- Select the `pairing-partner` primary agent and describe a small, real task.
- Enter `/pair` followed by a small, real task.

### What you should see

- `Pairing mode active` before substantive work
- Grounded framing and a design discussion before meaningful edits
- No `Pairing mode is not active` when activation succeeds
- No finished implementation before you have had a chance to weigh in on the approach

The activation marker is a signal, not the pairing experience itself; also evaluate what follows it. If it repeats, note the noise as feedback rather than treating it as a second activation.

If `Pairing mode is not active` appears, stop and inspect the copied files, skill ID, discovery path, and any existing skill-permission rules. Do not bypass the failure with `--auto`, a blanket permission override, or `default_agent`.

`opencode pair` is an unrelated built-in command that opens the web interface. It is not a substitute for `/pair`, and custom slash commands are tested interactively rather than with an assumed headless syntax.

## 3. Try the experimental standalone preview

Use a separate worktree or remove the integrated `.opencode` files from the previous setup so this path genuinely contains no Pairing Partner agent or command files. Copy only the skill:

```bash
mkdir -p "$TARGET/.agents/skills"
cp -R "$PP/.agents/skills/pairing-partner" "$TARGET/.agents/skills/"
```

Launch OpenCode and begin your prompt with `@pairing-partner`, followed by the task. The standalone preview should follow the portable pairing protocol after explicit activation, but it does **not** promise:

- The `Pairing mode active` or `Pairing mode is not active` markers
- Deterministic activation timing or failure reporting
- Integrated permissions, checkpoints, state, or other managed capabilities

## 4. Real-project review checklist

Use a task small enough to review comfortably, then score what actually happens rather than how polished the prose sounds.

| Behavior | What to look for |
| --- | --- |
| **Frame and synchronize** | The agent understands the existing project and discusses meaningful approaches and tradeoffs with you before implementation. |
| **Peer relationship** | Plans are proposals and questions invite your judgment; there is no quiz, grading, lecture, or lowered-status framing. |
| **Routine momentum** | Mechanical edits inside an agreed slice proceed without a fresh discussion or Pairing Partner approval prompt for every edit. |
| **Aligned implementation** | The changes match the slice you discussed and stay within the harness's normal permissions. |
| **Changed assumptions** | New information or a failing assumption reopens the design discussion instead of being silently absorbed. |
| **Explicit delegation** | “You decide” is respected without another confirmation loop, while the rationale and walkthrough remain. |
| **Walkthrough** | The agent explains the actual diff, code structure, tradeoffs, validation it really ran, and what that validation does not prove. |
| **Feedback** | Your questions receive substantive answers, and your chosen revisions are incorporated or discussed before another direction is chosen. |
| **Recap** | The agent reviews shared decisions, verification, and transferable patterns without grading you or writing a session note you did not request. |

Keep the transcript, final diff, model identifier, and date with your notes. A successful activation does not prove successful pairing, and a single session cannot prove long-term learning.

## 5. Scope and known limits

This dogfood should help answer whether the workflow is useful before investing in more infrastructure. It does not include a plugin, hooks, generator, persistent learner profile, MCP, second-harness support, additional commands, or a claim that the experimental and integrated experiences are equivalent.

After the trial, keep the resulting changes for review or discard the disposable worktree. Remove only the copied Pairing Partner files you created for this test; do not delete pre-existing project or global configuration.
