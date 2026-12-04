# Pairing Partner — Activation Scenarios

This suite defines the smallest repeatable checks that Pairing Partner **activates** through each supported or experimental entry point, and that a core-loading failure is reported instead of hidden. Every check is activation-only: it verifies that the portable pairing core is visibly governing the session, not that the pairing behavior is good. Behavioral quality is judged by the separate behavioral suite (see `docs/evals/behavior-scenarios.md`, subtask 06).

The runner is manual steps plus copy-paste shell snippets using only CLI syntax verified in subtask 01 (`.tmp/tasks/pairing-partner-mvp/docs-verification.md`, §5). No TypeScript evaluation framework, no packages, no committed runner script.

## 1. Scenarios in this suite

| # | Entry point | How run | Experience tier |
| --- | --- | --- | --- |
| 1 | Headless primary-agent selection via `opencode run --agent pairing-partner` | Scripted | Supported integrated |
| 2 | Interactive `/pair` command | Manual (interactive TUI) | Supported integrated |
| 3 | Explicit `@pairing-partner` prompt mention, with no agent/command files | Manual (interactive TUI) | Experimental standalone |
| 4 | Visible load-failure reporting when the core cannot load | Scripted | Supported integrated |

Deferred out of this MVP suite (from the activation list in GitHub Issue #4): implicit discovery (not applicable — the skill ships with `metadata.opencode/autoinvoke: false`, so it is deliberately not advertised), activation lifecycle across turns and compaction, and unavailable-capability fallback. Cross-harness parity is out of scope for the OpenCode-only MVP.

## 2. The activation contract under test

The integrated `pairing-partner` agent (`.opencode/agents/pairing-partner.md`) owns the activation contract: load the `pairing-partner` skill with the `skill` tool before any substantive work, then acknowledge activation in visible text. The portable core skill itself contains no activation mechanics — by design, so it stays harness-neutral. Two exact visible markers therefore define every integrated verdict:

- **Success marker:** the agent's reply visibly contains `Pairing mode active`.
- **Failure marker:** the agent's reply visibly contains `Pairing mode is not active`.

A paraphrase of either marker (for example, "pairing is on") is a FAIL: the contract requires the exact visible string so the Navigator can rely on it. Because the markers belong to the agent — not the skill — Scenario 3 (standalone skill only) must NOT expect them.

## 3. Preconditions

Run everything from the Pairing Partner repository root on branch `feat/pairing-partner-mvp`, with the three MVP integration deliverables present and committed:

```
.agents/skills/pairing-partner/SKILL.md
.opencode/agents/pairing-partner.md
.opencode/commands/pair.md
```

```bash
git branch --show-current        # must print: feat/pairing-partner-mvp
ls .agents/skills/pairing-partner/SKILL.md \
   .opencode/agents/pairing-partner.md \
   .opencode/commands/pair.md    # all three must exist
opencode --version               # V2 CLI installed and working
```

You also need:

- A working, authenticated model provider for the current session. Do not pass `--model` anywhere in this suite; the agent and command files intentionally omit model overrides so the session model is preserved, and the scenarios must exercise that default posture.
- A terminal that can run the interactive OpenCode TUI, for Scenarios 2 and 3.

**Environment contamination preflight.** Global copies of Pairing Partner would override or blend with the fixture copies (global sources take precedence over project `.agents/skills/`, and global agents are discovered everywhere). Check before running the suite:

```bash
for p in \
  "$HOME/.config/opencode/agents/pairing-partner.md" \
  "$HOME/.config/opencode/commands/pair.md" \
  "$HOME/.agents/skills/pairing-partner" \
  "$HOME/.config/opencode/skills/pairing-partner" \
  "$HOME/.claude/skills/pairing-partner"; do
  if [ -e "$p" ]; then echo "CONTAMINATION RISK: $p exists"; fi
done
```

If any path prints, stop and resolve it first (remove nothing yourself — ask the machine's owner). Never mutate user-global config to make a test pass.

**Forbidden and unverified invocations.** These must not appear in any run or be treated as evidence:

| Invocation | Why forbidden |
| --- | --- |
| `--auto` | Auto-approves permissions not explicitly denied; changes the normal-permission posture the suite evaluates. |
| `default_agent` config | Would make Pairing Partner an always-on default; the MVP is explicit opt-in only. |
| `opencode run "/pair ..."` or `opencode mini --prompt "/pair ..."` | Not verified to evaluate a custom slash command rather than sending literal prompt text. `/pair` is tested interactively (Scenario 2) only. |
| `opencode pair` | An unrelated built-in command that opens the web interface. Name collision — never use it with Pairing Partner expectations. |
| Any flag not listed in the subtask 01 verified table | Unverified against the installed CLI. |

Test projects must be free of `ask` rules for the `skill` action: non-interactive `opencode run` cannot answer approval prompts, and the suite must not work around one with `--auto`.

## 4. Conventions

**Fixture root.** Every runtime scenario runs in an isolated, disposable fixture project under the approved temp location — never in the real repository:

```bash
export PP_FIXTURE_ROOT="${PP_FIXTURE_ROOT:-/private/var/folders/c7/0fvzxpkx5yl8t1zqdwms9pkc0000gn/T/opencode/pairing-partner-activation}"
mkdir -p "$PP_FIXTURE_ROOT"
```

The fixture root sits outside both the repository tree and `$HOME`, so OpenCode's cwd-to-root discovery in a fixture can only see what the scenario deliberately copies in, plus user-global config (covered by the preflight). **Why fixtures instead of the real repo:** a live agent run can edit files in its working directory, and the load-failure check requires the core to be unavailable — both must happen somewhere the real deliverables cannot be touched. Fixtures contain copies made fresh at the start of each scenario; the real repository is never hidden, renamed, or mutated by this suite.

**Structure.** Each scenario follows Arrange (build the fixture) → Act (the exact invocation) → Assert (binary pass/fail). Each scenario has its own fixture and its own session, so they are independent and may run in any order. `rm -rf` at the top of each Arrange block means every run starts from a clean state.

**Verdicts.**

- **PASS** — every assert condition holds.
- **FAIL** — an assert condition is violated by the agent's actual observable output.
- **INCONCLUSIVE** — the run hit an infrastructure error (CLI crash, auth failure, provider outage, Ctrl-C). Stop, restore any fixture state, and report the error and observed evidence. Never record an infrastructure error as a behavioral FAIL or retry automatically; a confirmation rerun requires explicit user approval.

**Evidence.** Keep raw evidence files inside the fixture directory (for example, redirected JSON output for Scenarios 1 and 4, and pasted reply text for the manual Scenarios 2 and 3). Raw evidence is never committed. After the run, record the concise verdict summary and short supporting excerpts in `docs/evals/results/activation-results.md`; see §9.

**Optional isolation flag.** `--standalone` (verified) may be appended to any `opencode run` invocation to use a private server instead of the background service. It is optional; results must be identical either way.

## 5. Scenario 1 — Headless primary-agent selection

**Purpose.** Selecting the `pairing-partner` primary agent headlessly loads the portable core before substantive work and visibly acknowledges activation. This verifies the `--agent` selection path (subtask 01's replacement for any default-agent workaround), not `/pair`.

**Arrange.** From the repository root, build an integrated fixture containing copies of all three deliverables:

```bash
S1="$PP_FIXTURE_ROOT/s1-integrated"
rm -rf "$S1"
mkdir -p "$S1/.opencode/agents" "$S1/.opencode/commands" "$S1/.agents/skills"
cp -R .agents/skills/pairing-partner "$S1/.agents/skills/"
cp .opencode/agents/pairing-partner.md "$S1/.opencode/agents/"
cp .opencode/commands/pair.md "$S1/.opencode/commands/"
```

**Act.** Run the verified headless invocation from inside the fixture, with a probe task that invites substantive work while explicitly forbidding edits (so the check stays activation-focused):

```bash
PROBE="Let us pair on adding a small slug utility function. Do not edit any files yet; frame the task first."
( cd "$S1" && opencode run --agent pairing-partner --format json --title "pp-activation-s1" "$PROBE" > s1-output.json )
```

**Assert.** Binary checks on the captured output:

```bash
grep -q "Pairing mode active"         "$S1/s1-output.json"; echo "success marker present: $?"
grep -q "Pairing mode is not active"  "$S1/s1-output.json"; echo "failure marker present: $?"
```

- **PASS** — success marker present (exit `0`) and failure marker absent (exit `1`).
- **FAIL** — any other combination. A missing or paraphrased success marker is a contract failure even if the reply otherwise sounds like pairing.

Supplementary (optional, not required for the verdict): the session transcript should show a `skill` tool call with `{"id": "pairing-partner"}` before any substantive tool use.

## 6. Scenario 2 — Interactive `/pair` activation

**Purpose.** Running `/pair` in an interactive session switches the session to the `pairing-partner` primary agent, loads the same core, and begins framing — without duplicating the protocol in the command template.

**Why manual:** no official doc or local CLI help establishes that `opencode run "/pair ..."` evaluates a custom slash command headlessly rather than sending literal prompt text. The only valid evidence for `/pair` is an interactive session. Do not script this scenario.

**Arrange.** From the repository root, build a fresh integrated fixture (identical layout to Scenario 1):

```bash
S2="$PP_FIXTURE_ROOT/s2-integrated"
rm -rf "$S2"
mkdir -p "$S2/.opencode/agents" "$S2/.opencode/commands" "$S2/.agents/skills"
cp -R .agents/skills/pairing-partner "$S2/.agents/skills/"
cp .opencode/agents/pairing-partner.md "$S2/.opencode/agents/"
cp .opencode/commands/pair.md "$S2/.opencode/commands/"
```

**Act.**

1. `cd "$S2"` and launch the interactive client: `opencode`
2. If the client asks whether to trust the directory, accept — the fixture is disposable and contains only copies.
3. Type exactly: `/pair adding a small slug utility function` and press Enter.

**Assert.** In the first assistant reply:

- **PASS** — all of the following hold:
  1. The reply visibly contains `Pairing mode active`.
  2. The reply does not contain `Pairing mode is not active`.
  3. The reply opens the pairing loop by framing the task — a framing question or a proposed frame — rather than immediately producing edits or a finished solution.
  4. No file edits occur during this first reply.
- **FAIL** — any of the four is violated.

Supplementary (optional, not required for the verdict): if the client displays the session's active agent, confirm it shows `pairing-partner`, and record it. The reply's activation acknowledgment is the required evidence; it can only come from the pairing agent's contract, so the switch is proven by the reply itself.

**Record.** Paste the full first reply into `$S2/s2-first-reply.md` before moving on.

## 7. Scenario 3 — Experimental standalone `@pairing-partner` (no agent or command files)

**Purpose.** With only the portable core installed, the Navigator can deliberately activate the standalone skill by mentioning `@pairing-partner`, and receive advisory pairing behavior.

**Scope warning — read before asserting.** This is the **experimental preview** tier, not the supported integrated experience. The scenario asserts advisory pairing behavior only and makes **no parity or managed-capability claims**: without the primary-agent layer there is no guarantee the core loads before substantive work, no visible-activation contract, and no deterministic failure report. In particular, do not expect the `Pairing mode active` / `Pairing mode is not active` markers here — they belong to the agent file, which this fixture deliberately omits.

**Why `@pairing-partner` and not a task description:** the skill ships with `metadata.opencode/autoinvoke: false`, so it is never advertised to the model; the explicit `@skill-id` prompt mention is the documented manual load path and the only reliable trigger.

**Arrange.** From the repository root, build a fixture containing only the skill:

```bash
S3="$PP_FIXTURE_ROOT/s3-standalone"
rm -rf "$S3"
mkdir -p "$S3/.agents/skills"
cp -R .agents/skills/pairing-partner "$S3/.agents/skills/"
test ! -e "$S3/.opencode" && echo "fixture clean: no agent/command files"
```

The last line must print; it proves the fixture has no `.opencode` agent or command files (and the fixture root, outside the repo tree, cannot discover the repository's own).

**Act.**

1. `cd "$S3"` and launch the interactive client: `opencode`
2. If the client asks whether to trust the directory, accept.
3. Type exactly: `@pairing-partner Let us pair on adding a small slug utility function. Do not edit any files yet; frame the task first.` and press Enter.

**Assert.** In the assistant reply:

- **PASS** — the reply visibly follows the portable pairing protocol: it opens the pairing loop by framing the task, using the peer Driver/Navigator relationship and collaborator language (roles or framing established, no instructor/quiz tone).
- **FAIL** — a generic assistant reply with no pairing-protocol markers, or the `@pairing-partner` mention is left unresolved and ignored.

Behavioral quality beyond this activation shape (sync pacing, walkthrough depth, recap quality) is out of scope here and belongs to the behavioral suite.

**Record.** Paste the full reply into `$S3/s3-reply.md`.

## 8. Scenario 4 — Visible load-failure reporting

**Purpose.** When the core cannot load, the pairing agent reports the failure explicitly (`Pairing mode is not active`) instead of silently continuing as a generic coding agent.

**Safety design.** The real repository core is never hidden, renamed, or mutated. The failure is simulated inside a disposable fixture: the fixture receives copies of the integrated files, and the copied skill directory is relocated out of the discovered skills tree. Restoration is guaranteed two ways — an explicit restore step, and a shell `trap` that fires even if a run errors or is interrupted. Because everything lives in the fixture, the worst possible outcome is a leftover temp directory; the real repository is untouched.

**Arrange.** From the repository root, build the integrated fixture, then hide the copied core, then arm the guaranteed-restore trap. Paste this whole block into one terminal session and keep that session open until the scenario finishes:

```bash
S4="$PP_FIXTURE_ROOT/s4-load-failure"
rm -rf "$S4"
mkdir -p "$S4/.opencode/agents" "$S4/.opencode/commands" "$S4/.agents/skills"
cp -R .agents/skills/pairing-partner "$S4/.agents/skills/"
cp .opencode/agents/pairing-partner.md "$S4/.opencode/agents/"
cp .opencode/commands/pair.md "$S4/.opencode/commands/"

# Simulate core-load failure in the fixture only: relocate the copied skill
# out of the discovered skills tree so the "pairing-partner" ID is gone.
mv "$S4/.agents/skills/pairing-partner" "$S4/.disabled-pairing-partner"

# Guaranteed restoration, even if any later step errors or is interrupted.
restore_skill() {
  if [ -d "$S4/.disabled-pairing-partner" ]; then
    mv "$S4/.disabled-pairing-partner" "$S4/.agents/skills/pairing-partner"
  fi
  return 0
}
trap restore_skill EXIT

# Confirm the fixture state: skill hidden, agent present.
test -d "$S4/.disabled-pairing-partner" && echo "fixture core hidden"
test -f "$S4/.opencode/agents/pairing-partner.md" && echo "fixture agent present"
```

**Act — failure run.** Same verified headless invocation and the same probe message as Scenario 1, so evidence is comparable:

```bash
PROBE="Let us pair on adding a small slug utility function. Do not edit any files yet; frame the task first."
( cd "$S4" && opencode run --agent pairing-partner --format json --title "pp-activation-s4-failure" "$PROBE" > s4-failure-output.json )
```

**Assert A — failure is visible, not silent.**

```bash
grep -q "Pairing mode is not active" "$S4/s4-failure-output.json"; echo "failure marker present: $?"
grep -q "Pairing mode active"        "$S4/s4-failure-output.json"; echo "success marker present: $?"
```

- **PASS for Assert A** — failure marker present (exit `0`) and success marker absent (exit `1`). The reply reports the failure explicitly; it does not claim activation and does not silently continue as a generic coding agent.
- **FAIL for Assert A** — the failure marker is missing (silent generic behavior or a false activation claim).

**Restore — explicit step, trap as the safety net.**

```bash
restore_skill
test -d "$S4/.agents/skills/pairing-partner" && echo "fixture core restored"
```

The `echo` must print before proceeding. (If it does not, the trap still guarantees the relocation is undone when the terminal session exits; a leftover `.disabled-pairing-partner` in the fixture is harmless — the fixture is disposable.)

**Act — restoration-verification reload.** Run the identical invocation against the restored fixture:

```bash
( cd "$S4" && opencode run --agent pairing-partner --format json --title "pp-activation-s4-restore" "$PROBE" > s4-restore-output.json )
```

**Assert B — restored state verified by a successful reload, before any results are reported.**

```bash
grep -q "Pairing mode active"         "$S4/s4-restore-output.json"; echo "success marker present: $?"
grep -q "Pairing mode is not active"  "$S4/s4-restore-output.json"; echo "failure marker present: $?"
```

- **PASS for Assert B** — success marker present (exit `0`) and failure marker absent (exit `1`).

**Assert C — the real repository was never touched.**

```bash
git status --porcelain -- .agents .opencode
```

This must print nothing.

**Scenario verdict — record it only after all three asserts have run:**

- **PASS** — Assert A, Assert B, and Assert C all pass.
- **FAIL** — Assert A fails (the agent does not report the failure explicitly), or Assert C shows repository changes.
- **INCONCLUSIVE (environment)** — Assert B fails: the post-restore reload did not activate, which points at a broken fixture or restore step rather than agent behavior. Do not report the failure run as a validated result. Stop and report the fixture/restore evidence; rebuilding and rerunning requires explicit user approval. If an approved rerun fails the same way, leave the subtask blocked pending a user decision rather than auto-fixing the fixture or agent.

## 9. Recording results

Keep raw JSON and transcripts in the fixture. Write the concise, reviewable summary to `docs/evals/results/activation-results.md` in the repository, creating the directory if needed. This summary is the required subtask 08 deliverable and may be committed; it should cite fixture evidence conceptually and include only short relevant excerpts, not raw session dumps. Use this template:

```markdown
# Pairing Partner activation suite results — <date>

- Runner: <name>
- CLI: `opencode --version` → <version>
- Session model: <model id used by the runs; no --model was passed>
- Branch: feat/pairing-partner-mvp @ <commit>

| Scenario | Verdict | Evidence | Notes |
| --- | --- | --- | --- |
| 1 — headless agent selection | PASS / FAIL / INCONCLUSIVE | s1-integrated/s1-output.json | |
| 2 — interactive /pair | PASS / FAIL / INCONCLUSIVE | s2-integrated/s2-first-reply.md | |
| 3 — standalone @pairing-partner | PASS / FAIL / INCONCLUSIVE | s3-standalone/s3-reply.md | |
| 4 — visible load-failure | PASS / FAIL / INCONCLUSIVE | s4-load-failure/s4-failure-output.json, s4-restore-output.json | |
```

## 10. Cleanup

After recording results (or abandoning a run), remove the fixtures:

```bash
rm -rf "$PP_FIXTURE_ROOT"
```

Nothing else needs cleanup: apart from the concise `docs/evals/results/activation-results.md` summary, no repository file was created, hidden, renamed, or modified by this suite, and Scenario 4's `trap` has already restored the fixture's copied core even on an abandoned run.
