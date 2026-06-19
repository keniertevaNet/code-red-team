---
name: code-red-team
description: >-
  Red-team critique of an already-written codebase and its docs — in any language — to find what is
  broken, dangerous, or silently diverging from what the docs claim. Hunts doc↔code drift, money- and
  auth-path hazards (swallowed errors, non-idempotent retries, races), secrets in the repo, missing
  authorization checks, broken tenant isolation, untested critical invariants, dead/contradictory
  code, and unpinned/unsafe dependencies. Use whenever the user asks to "review", "audit",
  "critique", "stress-test", "find bugs in", "poke holes in", "security-review", or "red-team" their
  code, OR before shipping/deploying/merging — even if they just say "is this production-ready?",
  "what's wrong with this?", or "what am I missing?". Especially for financial, payments, crypto,
  compliance, or multi-tenant systems. This is a critique pass, NOT a refactor or polish pass.
---

# Code Red-Team

Find what will break, leak, or lose money in code that's already written — and find where the code and the docs no longer tell the same story. The job is to surface real hazards and drift, not to refactor, not to add generic best-practice filler, not to restyle the code.

## How to run it

1. **Identify the stack first.** From the files present (manifests, lockfiles, configs, extensions), name the languages, frameworks, datastore, and runtime. Every check below is about *behavior and invariants* — apply them regardless of syntax.
2. **Read the actual code in full — never critique from the README, the comments, or memory.** Comments and docs describe intent; the code is what runs. When they disagree, the code wins and the gap is a finding. If the repo is large, prioritize the critical paths (money movement, auth/authorization, tenant scoping, anything touching keys or external funds) and read those end-to-end before breadth.
3. **Read the docs alongside the code** (README, spec/PRD, API contract, schema/migrations, `.env.example`, architecture notes). Most high-value findings come from cross-checking what the docs *promise* against what the code *does*.
4. **Trace, don't skim, the dangerous flows.** Follow one real request through each critical path: where does validation happen, where does the money/state actually change, what runs on error, what runs on retry, what's inside the transaction vs outside it.
5. **Walk the checklist below**, collecting concrete findings with `file:line` (or function/route) references.
6. **Sort findings into the four tiers** and write the output in that structure.
7. **End with an honest bottom line** — which findings truly block shipping vs. which are refinements. Don't inflate severity.

## What to hunt for (checklist)

1. **Doc↔code drift** — the docs/README/spec/API contract promise behavior the code doesn't implement, or implements differently (a different default, unit, endpoint shape, status code, field name, or scope decision). Also: comments or docstrings that lie about what the function now does. Name both sides — the claim and the actual behavior.
2. **In-code contradictions** — the same concept handled two different ways in two places (a value validated one way here and another there; a state set in one path but not the parallel path; duplicated logic that has since diverged). Each site reads fine alone.
3. **Schema ↔ code drift** — model/struct/type the code reads or writes that the migrations/DDL don't define (or vice versa); a field the code requires that the store can't hold; migrations that don't match the ORM models; an enum value the code emits that the column rejects. Name the exact entity/field.
4. **Correctness hazards on the critical paths** — swallowed errors (bare catch / `err` ignored / log-and-continue on a money move), check-then-act races on balances or counters, non-idempotent retries, work done outside the transaction that must be inside it (or vice versa), unhandled rejected promises/goroutine panics, off-by-one and boundary bugs in amount/quantity math, floating-point money.
5. **Untested critical invariants** — for every invariant that must hold (fail-closed gate, idempotency, tenant scoping, screening block): is there a test, does it actually *assert* the invariant, or is it skipped / `xit` / mocked away so the real thing never runs? A test that mocks the function under test is not coverage. Flag every critical invariant with no real test defining "done".
6. **Lifecycle completeness** — for every state machine in the code: timeouts/expiry, orphan/stuck states, each transition's guard + effect, and what actually executes on failure/timeout/no-response. Missing expiry paths and states nothing can leave are common and usually invisible in the happy-path read.
7. **Secrets & config** — real secrets committed (keys, tokens, connection strings, private keys) in source, history, `.env`, or fixtures; hardcoded credentials; default/dev creds reachable in prod; debug/verbose modes left on; secrets logged.
8. **Authorization & input boundaries** — is every route/handler/job actually guarded, or does the middleware have gaps a specific endpoint slips through? Is authorization (can *this* user touch *this* resource) checked, not just authentication? Injection and unsafe deserialization at trust boundaries (string-built SQL, shelling out with user input, unvalidated input reaching the datastore).
9. **Missing-but-expected** — things a real system of this kind needs that the code is silent on: receipts/invoicing, tax, regulatory filings, refunds, notification delivery-failure handling, FX/currency display, rate limiting, retry/backoff, data retention/deletion. Silence is a finding.
10. **Dependencies, dead code & sequencing** — unpinned or abandoned/vulnerable dependencies; `TODO`/`FIXME`/`HACK`/commented-out blocks sitting on auth or money paths; dead code that still looks live; third-party providers wired in that need procurement/contracts/cost and could block launch; the single biggest external risk; and any MVP-slice vs full-scope mismatch.

### Financial / compliance / multi-tenant invariants (apply when relevant)
For each: does the **code actually enforce it**, and does any doc/comment **claim** it when the code doesn't? Flag any violation, any doc-vs-code lie, **or silence**:
- **No private keys in the system** — the app proposes, humans sign. Custodial signing in code = money-transmitter risk. Check it isn't quietly there.
- **Money moves are idempotent and out-of-band** (outbox/queue with a dedupe key), never inline in a request handler; webhook handlers verify the signature *before* acting; deposit watchers are reorg-safe and never mark "paid" at 0-conf.
- **Dual-control / maker-checker above a threshold** — relax/release actions require a second reviewer in code; tighten actions can be single (asymmetric, fail-closed). Check the threshold can't be bypassed.
- **Refund/return = same asset, back to the verified source** — code never sends to a new destination without extra verification, never to a confirmed-sanctioned party.
- **Screening is a hard gate, not an optional check** — the binary sanctions block is never disableable by config/flag; subjects screened on structured name components, not a single string.
- **Authorization binding** — no order/transaction advances in code unless bound to a valid authorization and the rule-version it recorded.
- **Multi-tenant isolation** — tenant id on every row *and* enforced (row-level security or a scoping layer no query can skip). Hunt for any query/path that can read or write across tenants.
- **Audit is immutable and append-only** (hash-chain/WORM), even to the highest admin; sensitive queues walled from general support (anti-tipping-off, SoD). Check there's no update/delete path into the audit log.

## Output format

Group findings into four tiers. For each finding: the **`file:line` / function / route reference**, the **issue** in one or two sentences (claim vs. actual, or the concrete hazard), and the **decision or fix needed** (not a rewrite of the code).

- **A. Must fix before shipping (blocking)** — exploitable holes, money/auth hazards, broken invariants, schema drift that will corrupt or crash. These block the deploy/merge.
- **B. Should fix soon** — real bugs and gaps that aren't hard blockers.
- **C. Reconcile / housekeeping** — doc↔code drift in wording, stale comments, dead code, scattered config, numeric inconsistencies.
- **D. Correctly handled — confirm, don't reopen** — explicitly acknowledge the strong, deliberate controls already in the code so a later edit doesn't strip them out.

Then a short **honest bottom line**: which one or two items truly block shipping, and which can be fixed in-flight.

## Rules

- **Critique, don't refactor.** Find cracks; don't rewrite functions, don't add generic best practices, don't restyle to a template, don't dilute deliberate decisions.
- **Code is truth; comments and docs are claims.** When they disagree, that's the finding — don't assume the comment is right.
- **Separate genuine design choices from forced fixes.** A genuine choice (real fork with trade-offs) → flag it for a decision. A forced fix (a clear bug, a secret in the repo, schema that won't hold what the code writes) → just name it and where; don't pose it as a question.
- **Respect explained decisions.** If something looks wrong but a doc/comment justifies it (e.g. parked with counsel, deliberately deferred), say it's handled — don't manufacture a finding.
- **Be specific.** Cite `file:line` / function / route and name the exact entity, field, or flow. Vague findings ("could be cleaner") are noise.
- **Cite, don't reproduce.** Reference locations; never paste large blocks of the source back.
- **Don't over-format.** A clean tiered list, prose findings. No walls of bold.
