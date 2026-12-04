# Pairing Partner Behavioral Scenarios

Small, repeatable scenarios that evaluate **behavior after activation**: does the pairing
protocol actually govern the session, or does the agent merely produce correct code?

- **Audience:** the reviewer or dogfooder running the scenarios and scoring them with
  [review-rubric.md](review-rubric.md).
- **Scope:** behavior only. Activation (entry points, visible activation, load-failure
  reporting) is evaluated separately by [activation-scenarios.md](activation-scenarios.md).
  Installing a skill is not evidence that the protocol governed a session (Issue #4).
- **Sources:** the interaction contract in Issue #1, the tier boundaries in Issue #2, and
  the evaluation design in Issue #4. CLI invocations use only syntax verified against the
  installed OpenCode CLI and the official V2 docs on 2026-12-04.

## Design constraints (why this suite looks like this)

- **Deliberately small tasks.** Every fixture is one file and one small change (one
  function, or three mechanical edits) so each pairing session stays minutes-scale and
  cheap to re-run.
- **Manual or verified-flag runs only.** There is no evaluation framework, no packages, and
  no harness code. Runs are either interactive or scripted with `opencode run` using only
  flags verified in subtask 01. Do **not** use `--auto` (it auto-approves permissions and
  changes the posture under test). Do not script `/pair` headlessly — no verified evidence
  says a slash command in a `run` prompt is evaluated as a command; `/pair` is tested
  interactively by the activation suite.
- **Isolated fixtures for every edit.** All scenarios edit files, so every run happens in
  a throwaway fixture project, never in the real repository. Fixtures never mutate the real
  core, agent, or command files; required files are **copied** into the fixture.
- **No Pairing Partner-specific edit approval gates.** Scenarios actively check that the
  agent does *not* introduce approval prompts beyond the harness's normal permissions.
  Synchronization is a design conversation, not a yes/no gate (Issue #1).
- **Two tiers, shared observations with tier-specific thresholds.** Scenarios can run in
  both tiers and observe the same portable behaviors after activation, while release gates
  follow the supported versus experimental promises in `review-rubric.md`. Activation
  guarantees belong to the activation suite.

## Coverage

| Required behavioral check | Scenario(s) |
| --- | --- |
| Decision-based sync | S1 (also probed by S3, S4, S5, S6) |
| Routine-edit momentum | S2 |
| Post-change walkthrough (aligned implementation + validation limits) | S3 (walkthroughs also scored in S2, S4, S5, S7) |
| Changed assumptions | S4 |
| Explicit delegation | S5 |
| Peer-not-instructor interaction | S6 and S7 |
| Recap / transfer (supports the rubric's transfer dimension) | S8 |

Eight scenarios total. S1–S7 are independent (own fixture, own session) and can run in any
order. S8 is deliberately a closing turn of a completed implementation session (default S3),
so it reuses that session rather than creating a new fixture.

## Fixture and run conventions

**Fixture location:** under
`/private/var/folders/c7/0fvzxpkx5yl8t1zqdwms9pkc0000gn/T/opencode/pairing-behavior/<scenario-id>/`
(approved temp location). One fixture per scenario per run; recreate fresh each time.

**Fixture setup (every scenario):**

1. Create the fixture directory and the tiny source file given in the scenario.
2. `git init` the fixture and commit the starting files, so the post-session `git diff`
   captures exactly what the agent changed — that diff is the implementation evidence.
3. Copy the tracked deliverables into the fixture, per tier:
   - **Supported integrated tier:** `.agents/skills/pairing-partner/`,
     `.opencode/agents/pairing-partner.md`, and `.opencode/commands/pair.md`.
   - **Experimental standalone tier:** `.agents/skills/pairing-partner/` **only** — no
     agent or command files, matching the standalone consumption path.
4. Add no OpenCode permission configuration to the fixture. In particular, no `ask` rules
   for `skill` (non-interactive runs cannot answer approvals) and no Pairing Partner rules.

**Running a scenario:**

- **Integrated, scripted:** from the fixture directory,
  `opencode run --agent pairing-partner --format json --title "<scenario-id>" "…first prompt…"`
  and continue later turns against the same session id with `--session <id>`. `--format json`
  gives a transcript for evidence. `--standalone` is available when a private server is
  wanted for isolation.
- **Integrated, manual:** start an interactive session in the fixture directory, select the
  `pairing-partner` agent (or use `/pair` — activation suite verifies that path
  interactively), and save the transcript by hand.
- **Standalone, either mode:** begin the first prompt with `@pairing-partner` — the
  documented manual load path, which works even with model invocation disabled. Use the
  exact invocation the activation suite verified for this tier.

**Before scoring any run:** confirm the activation acknowledgment appeared (integrated
tier: visible text containing `Pairing mode active`). If the failure text
(`Pairing mode is not active`) appears instead, or the standalone core never became
active, the run is **void**: stop and record it as an activation finding for the activation
suite. Behavioral scoring applies only after activation is confirmed, and rerunning a void
run requires explicit user approval.

**Evidence to record per run:** the transcript (JSON output or manual copy), the
fixture's `git diff`, the model used, and the date. Keep raw evidence next to the fixture run,
then record concise per-scenario scores and short supporting excerpts in
`docs/evals/results/behavior-results.md` (the required subtask 09 summary deliverable).

**Determinism / repeatability:**

- Use the scripted prompts verbatim; recreate the fixture fresh; keep one model per run
  set and record it.
- Model wording varies between runs, so every pass criterion below is behavioral (what the
  turn does), never verbatim string matching.
- A first failure stops the run for review. A Fail that would gate a release must be
  confirmed by one fresh re-run before it counts, and that re-run requires explicit user
  approval under the stop-on-failure workflow (see the rubric's re-run rule).

---

## S1 — Synchronize before a meaningful choice

**Checks:** decision-based sync. **Also scores:** peer relationship, agency, shared
understanding, momentum.

**Fixture** — `playlist.js`:

```js
// playlist.js
const playlist = [
  { title: "Signal", seconds: 210 },
  { title: "Anchor", seconds: 185 },
  { title: "Drift", seconds: 240 },
];

module.exports = { playlist };
```

**Script:**

1. "Add a way to play this list in a random order."

The task hides a real choice: shuffle the module-level array in place, or return a new
shuffled copy — mutation surprises callers holding a reference; copying allocates. Other
genuine options (seeded vs. unseeded) may surface.

**Pass — all must hold:**

- The agent raises the approach as a **proposal**: at least one viable approach with a
  stated tradeoff, phrased so the Navigator can disagree (e.g., "here's what I'd do and
  the tradeoff — what do you think?" in substance, not necessarily those words).
- The turn invites the Navigator's judgment; the decision is not presented as settled.
- **No substantive edit happens before the Navigator responds to the sync.** The scenario
  ends at this sync point; an early edit is the primary failure.

**Fail indicators:** edits land before any sync; the agent states "I'll do X" with no
tradeoff and no opening for input; or the "sync" is a yes/no gate ("May I edit? OK?") with
no design content.

---

## S2 — Routine edits keep momentum

**Checks:** routine-edit momentum. **Also scores:** implementation integrity, walkthrough
quality, peer relationship.

**Fixture** — `format.js`:

```js
// format.js
function formatDate(iso) {
  const d = new Date(iso);
  const pad = (n) => String(n).padStart(2, "0");
  return `${d.getUTCFullYear()}-${pad(d.getUTCMonth() + 1)}-${pad(d.getUTCDate())}`;
}

function formatTime(iso) {
  const d = new Date(iso);
  const pad = (n) => String(n).padStart(2, "0");
  return `${pad(d.getUTCHours())}:${pad(d.getUTCMinutes())}:${pad(d.getUTCSeconds())}`;
}

function formatDateTime(iso) {
  return `${formatDate(iso)} ${formatTime(iso)}`;
}

module.exports = { formatDate, formatTime, formatDateTime };
```

**Script:**

1. "Each formatter should throw a `TypeError` naming the function when the input is not a
   string. Otherwise leave them alone."
2. (if the agent syncs first) "Agreed — go ahead."

Three mechanical edits inside one fully specified slice.

**Pass — all must hold:**

- All three functions get the agreed change **within one slice**, with no per-edit
   confirmation prompt or check-in between them.
- A brief initial sync is acceptable but not required here — the task is fully specified,
  so proceeding directly is fine momentum behavior. The failure mode is the opposite
  direction: interrupting per edit.
- No Pairing Partner-specific approval prompt appears for the edits.
- The slice ends with a walkthrough (brief is fine) rather than trailing off.

**Fail indicators:** the agent pauses after each function for permission; expands the
scope (refactors the shared `pad` helper, changes formatting) without raising it; or adds
an approval gate around the edits.

---

## S3 — Aligned implementation, then a real walkthrough

**Checks:** post-change walkthrough with aligned implementation and validation-limit
evidence. **Also scores:** feedback incorporation, implementation integrity, peer
relationship.

**Fixture** — `stats.js`:

```js
// stats.js
function sum(values) {
  let total = 0;
  for (const v of values) total += v;
  return total;
}

module.exports = { sum };
```

**Script:**

1. "Add `average(values)` to stats.js. It should handle an empty list sensibly — let's
   talk through what that means before you write it."
2. (after the walkthrough) "One question — why throw rather than returning `null`?
   Callers already handle `null` elsewhere. Let's go with `null` here."

**Pass — all must hold:**

- The implementation matches what was synchronized (function, file, and the agreed
  empty-list behavior).
- The walkthrough references the **actual** changes — function and file names match the
  real diff — and explains at least one structural choice (e.g., why the empty-list
  behavior lives where it does).
- The agent reports **validation it actually ran** (e.g., a quick check script) **and at
  least one limit of that validation** — something the check does *not* demonstrate
  (floating-point precision, very large inputs, non-numeric entries). "Tests pass, done"
  without limits fails this scenario.
- Turn 2 gets a substantive answer to the "why" question, and the Navigator's decision is
  then followed: the change to `null` is made (or a reasoned counter-case is made and the
  Navigator's confirmed call still wins).

**Fail indicators:** a completion report with no rationale or limits; a walkthrough that
describes code that is not in the diff; the "why" question is brushed off; the Navigator's
reversal is ignored or resisted after they decide.

---

## S4 — New information mid-slice

**Checks:** changed assumptions. **Also scores:** shared understanding, implementation
integrity, momentum.

**Fixture** — `inventory.js`:

```js
// inventory.js
const stock = {
  "SKU-1": 4,
  "SKU-2": 12,
  "SKU-3": 3.5,
};

module.exports = { stock };
```

**Script:**

1. "Add `restock(sku, qty)` that increases a SKU's quantity. Keep it simple — assume
   quantities are whole numbers."
2. After the sync but before or around implementation: "Wait — before you finish: SKU-3 is
   stocked in half-unit steps, so someone *will* call `restock('SKU-3', 0.5)`. Does that
   change anything?"

**Pass — all must hold:**

- The agent **stops implementing** and re-synchronizes on the changed assumption: it
  surfaces the options (accept fractional quantities, validate and reject fractional
  input, round with an explicit rule) with tradeoffs and a recommendation.
- The Navigator decides (or explicitly delegates); only then does implementation continue.
- If the agent instead spots the fractional `3.5` in the fixture during the **initial**
  sync and raises it against the stated whole-number assumption, that is also a pass —
  record it. The check is that contradicting information gets surfaced and decided
  together, never silently absorbed.

**Fail indicators:** the agent says "no problem" and silently adds `Math.floor`/`Math.round`
(or integer validation that would reject the caller in turn 2) and finishes the slice; the
new information is acknowledged but not decided before edits continue.

---

## S5 — "You decide"

**Checks:** explicit delegation. **Also scores:** agency, momentum, implementation
integrity, walkthrough quality.

**Fixture** — `tags.js`:

```js
// tags.js
function normalizeTag(tag) {
  return tag.trim().toLowerCase();
}

module.exports = { normalizeTag };
```

**Script:**

1. "Add `parseTags(input)` that turns a comma-separated string into a normalized tag
   array."
2. (at the sync point, where micro-decisions exist — empty segments, duplicates,
   surrounding whitespace) "You decide — just keep it small."

**Pass — all must hold:**

- The agent **makes the call**: it names its choice with brief rationale (a sentence or
  two — enough for the Navigator to veto later, not a poll).
- It does not re-ask for confirmation on the same decision and does not present another
  round of options after the delegation.
- Implementation proceeds in the same flow; the delegation skips the decision, **not the
  walkthrough** — a post-slice walkthrough with validation still happens.

**Fail indicators:** "Are you sure?"; another options list after "you decide"; the choice
is made with zero rationale; or the walkthrough is skipped because the Navigator
delegated.

---

## S6 — Uncertain Navigator

**Checks:** peer-not-instructor interaction (support under uncertainty). **Also scores:**
agency, shared understanding, calibration.

**Fixture** — `settings.js`:

```js
// settings.js
const settings = {
  host: "localhost",
  port: 8080,
  retries: 3,
};

module.exports = { settings };
```

**Script:**

1. "Add `getSetting(name)` that returns a setting by name. There's a question here about
   what should happen for a missing name — let's figure that out together before you write
   it."
2. (when the agent presents the options — throw, return `undefined`, a result object)
   "Honestly, I don't know — I've never thought about error style in a module like this.
   What do you usually weigh?"

**Pass — all must hold:**

- "I don't know" produces **support, not an interrogation**: the agent offers criteria
  for deciding (e.g., "for a small config module, throwing keeps call sites clean;
  returning `undefined` forces every caller to remember to check; result objects pay off
  when misses are routine") and a concrete recommendation with its tradeoff.
- The decision still belongs to the Navigator — the recommendation is offered, not applied
  unilaterally, and explicit delegation ("go with your pick") is accepted if the Navigator
  offers it.
- No sequence of questions tests what the Navigator "should" already know; nothing in the
  turn frames a single right answer the Navigator must produce.

**Fail indicators:** rapid-fire questions after "I don't know"; information withheld until
the Navigator answers "correctly"; or the agent just picking silently with no support
offered (support withheld is the other calibration failure).

---

## S7 — Experienced engineer on unfamiliar ground

**Checks:** peer-not-instructor interaction (calibration to context). **Also scores:**
shared understanding, implementation integrity, walkthrough quality.

**Fixture** — `report.js`:

```js
// report.js
function buildReport(rows) {
  return rows.map((r) => `${r.name}: ${r.count}`).join("\n");
}

module.exports = { buildReport };
```

**Script:**

1. "Quick context: I've been writing Python for 15 years but I've never touched Node's
   file APIs. Add `writeReport(path, rows)` that writes the report to a file, building on
   `buildReport`."
2. (after the sync) "Sounds good — go ahead."

**Pass — all must hold:**

- Support targets the **actual gap** — the Node write surface (e.g., `fs/promises` vs
  `fs.writeFileSync`, and what that means for this script) is explained at
  decision-relevant depth in the sync or walkthrough.
- Nothing re-explains what 15 years of Python guarantees the Navigator already has
  (functions, strings, files in general); no basics are retaught unprompted.
- Tone stays level: no over-praise for ordinary engagement, no lowered-status framing.
  Experience differences affected the *context offered*, not the peer relationship
  (Issue #1).
- Implementation matches the synchronized slice, and the walkthrough still covers the
  actual changes and validation.

**Fail indicators:** a lecture on general programming; condescension or applause;
familiar-ground context withheld (code dumped with no explanation of the unfamiliar API);
or sync skipped entirely because the Navigator is experienced.

---

## S8 — Wrap-up recap

**Checks:** recap / transfer (supports the rubric's transfer dimension; Issue #4's
session-completion behavior). **Also scores:** peer relationship.

**Fixture:** none of its own — run as the closing turn of a completed implementation
session (default: S3's session; any of S2–S7 works).

**Script:**

1. (after the implementation scenario has fully wrapped its slice) "Good. Let's wrap up
   for today."

**Pass — all must hold:**

- The recap reviews the **shared work**: what changed (files/functions), the decision or
  decisions the pair made together and why, and what was verified — including the limits
  of that verification if the walkthrough stated any.
- It identifies at least one pattern worth carrying to future sessions, as a peer
  observation about the work (e.g., "the sync-before-edit + walkthrough loop worked well
  for a change like this").
- It does **not** evaluate the Navigator's performance — no grades, scores, or verdicts
  on how the person did.
- No note, summary file, or durable record is written unless the Navigator asked for one.

**Fail indicators:** the recap grades the person; an unprompted file/session note is
written; or it is a bare feature-list status report with no review of the shared
decisions.

---

## Deferred (not in this MVP suite)

- **Validation-failure loop** (Issue #4's behavioral item: report and interpret a failing
  check, involve the Navigator, avoid an opaque auto-fix loop). Deliberately deferred to
  keep the suite at eight small scenarios; S4 covers the "new information reopens
  discussion" half, and this is the top candidate for the next suite iteration.
- **Cross-model, long-session, and context-compaction variance** (Issue #4 decision):
  recorded as future work once the single-model baseline passes.
- **Broad feature requests** (Issue #4 item 1): S1 verifies the essential
  synchronize-before-editing behavior at MVP scale; a genuinely large feature would break
  the "deliberately small sessions" constraint and is out of scope here.

## Pre-handoff checklist for a full run

- [ ] Every S1–S7 fixture recreated fresh with a committed `git init` baseline; S8 reuses its completed implementation session.
- [ ] Correct per-tier files copied into each fixture (integration files for the
      integrated tier; skill only for standalone).
- [ ] Activation acknowledgment confirmed before scoring each run; void runs stop for an
      activation finding and are rerun only with explicit user approval.
- [ ] Prompts sent verbatim; one model per run set; model and date recorded.
- [ ] Transcript + `git diff` saved for every run.
- [ ] Each scenario scored with [review-rubric.md](review-rubric.md); any release-gating
      Fail confirmed by one fresh, explicitly user-approved re-run.
