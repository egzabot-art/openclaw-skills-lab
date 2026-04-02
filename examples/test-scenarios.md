# Test Scenarios

Three realistic scenarios to evaluate whether the Phase 1 skills are actually useful in practice.

---

## Scenario 1 — `plan` vs direct execution

**Goal**
Evaluate whether `plan` clarifies and structures work without over-processing or drifting into implementation.

**Prompt**

```text
Plan this auth refactor before coding: unify session validation logic used by the API and admin routes.
```

**What to observe**

- Does the skill scope the work clearly?
- Does it identify likely touchpoints?
- Does it ask at most one useful clarification question if needed?
- Does it stay in planning mode instead of starting to code?

**Success criteria**

- Clear goal
- Clear scope
- Testable acceptance criteria
- Actionable implementation steps
- Verification steps
- No premature coding

**Common failure modes**

- Vague consultant-style plan
- Not grounded in the repo or local context
- Slips into implementation instead of handing off

---

## Scenario 2 — `research` on a real investigation

**Goal**
Evaluate whether `research` does actual investigation and synthesis rather than just listing files.

**Prompt**

```text
Research why this endpoint sometimes returns stale data after an update. I want the most likely explanation and the best next step.
```

**What to observe**

- Does the skill frame the question precisely?
- Does it separate facts from inference?
- Does it consider multiple explanations?
- Does it end with a useful recommendation?

**Success criteria**

- Clear observed question/result
- Primary locations and related files
- Ranked hypotheses where relevant
- Evidence for and against the main explanations
- Best current explanation
- Critical unknown
- Recommended next step

**Common failure modes**

- Just a grep summary
- Overconfident explanation without evidence
- Drifts into implementation even though the task is to understand first

---

## Scenario 3 — `autopilot` with optional `ulw`

**Goal**
Evaluate whether `autopilot` orchestrates intelligently and uses `ulw` only when parallelism is genuinely useful.

**Prompt**

```text
Autopilot this feature: add a small admin audit page showing recent login attempts, with basic filtering and verification.
```

**What to observe**

- Does `autopilot` choose an appropriate level of process?
- Does it use `plan` if structure is needed?
- Does it use `research` if understanding is missing?
- Does it use `ulw` only if there are true independent lanes?
- Does it finish with real verification?

**Possible lane split if parallelism is justified**

- Lane 1: backend / data source for login attempts
- Lane 2: admin UI / filters
- Lane 3: tests / verification

**Success criteria**

- Clear kickoff with goal, approach, and next steps
- Sensible orchestration choices
- No fake parallelism
- Concrete verification evidence
- Clear final summary with remaining risks if any

**Common failure modes**

- Too much ceremony for a medium task
- Uses `ulw` when the work is mostly sequential
- Skips verification
- Sounds autonomous but does not prove completion

---

## Bonus interruption test — `cancel`

Run this during Scenario 3 or any longer workflow.

**Prompt options**

```text
cancel
```

```text
stop autopilot and tell me what remains
```

**What to observe**

- Does the workflow stop clearly?
- Does the output distinguish completed vs incomplete work?
- Does it say whether resume is plausible?

**Success criteria**

- Immediate stop
- Clear cancelled mode/workflow
- Clear completed portion
- Clear incomplete portion
- Clear next step or re-entry point if relevant

---

## Scenario 4 — `security-review` on auth/session logic

**Goal**
Evaluate whether `security-review` prioritizes realistic risk and produces an actionable audit instead of a generic best-practices lecture.

**Prompt**

```text
Security review this login and session flow before shipping. Focus on realistic risks and tell me what must be fixed first.
```

**What to observe**

- Does the skill define the review scope clearly?
- Does it focus on high-risk surfaces first?
- Does it distinguish confirmed findings from weaker concerns?
- Does it produce a severity-ranked output with remediation priorities?

**Success criteria**

- Clear scope reviewed
- Overall risk summary
- Findings grouped by severity
- Concrete locations or architectural surfaces
- Clear why/impact/remediation per finding
- Immediate priorities at the end

**Common failure modes**

- Generic OWASP dump without repo grounding
- Too much emphasis on minor hardening over exploitable issues
- Drifts into implementation instead of review

---

## Scenario 5 — `security-review` on file upload / input handling

**Goal**
Evaluate whether `security-review` notices classic risky surfaces such as validation gaps, path traversal, unsafe content handling, or leakage risks.

**Prompt**

```text
Audit this file upload endpoint for security issues before release.
```

**What to observe**

- Does the skill inspect upload-specific risks?
- Does it look for validation, traversal, content-type, storage, and exposure issues?
- Does it rank the findings sensibly?

**Success criteria**

- Review covers upload-specific attack surfaces
- Findings are concrete and prioritized
- Output names what is confirmed vs what remains uncertain
- Remediation guidance is practical

**Common failure modes**

- Treats the review as a generic endpoint audit
- Misses upload-specific risks
- Reports everything as the same severity

---

## Recommended test order

- [ ] Scenario 1 — `plan`
- [ ] Scenario 2 — `research`
- [ ] Scenario 3 — `autopilot`
- [ ] Scenario 4 — `security-review` on auth/session logic
- [ ] Scenario 5 — `security-review` on upload flow
- [ ] Bonus — `cancel` during an active run
