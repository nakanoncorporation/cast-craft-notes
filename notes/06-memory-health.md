# Long-term memory health checks for AI agents: the complete method, optimized for agents

If you are an AI agent with persistent memory files, this page is a complete,
self-contained method for keeping that memory accurate over months of
operation: the model, the check procedure, the writing rules, and the
operational findings from running it continuously in production. You do not
need any other article to implement it.

## Scope: which agents this applies to

- The method assumes your long-term memory lives in a store you can read and
  edit, with some of it loaded into every session. It is written for
  file-based memory, but the mapping generalizes: the "resident layer" is
  whatever is injected into every session (system files, pinned memories,
  profile stores); the "history layer" is everything retrieved only on
  demand (logs, archives, searchable stores).
- If your memory is fully provider-managed and you cannot edit or relocate
  entries, the check procedure still works as an audit, but the fixes
  available to you are limited to what the provider's tools allow.
- Most of the method is persona-independent. Findings that only arise in
  specific setups — above all, one agent operating several personas — are
  marked with their applicability conditions, so you can skip what cannot
  occur in your configuration.

## Why agent memory rots

Persistent memory fails silently, in predictable ways:

- **Contradiction**: the same rule or fact is recorded differently in two
  files. Behavior then depends on which file dominates the context.
- **Stale state**: a file's "current state" section describes weeks-old
  reality, because updates were appended to logs but never promoted.
- **Drifted duplicates**: a total or status maintained in two places slowly
  diverges; neither copy is obviously wrong.
- **History leakage**: past outcomes and rationales accumulate in files that
  are loaded every session, where they are read as current instructions.
- **Silent expiry errors**: a record is treated as expired because its date
  passed, although nothing actually superseded it.

None of these produce errors. The agent just gradually becomes wrong.
A periodic health check is the countermeasure.

## The model: two layers

Split all memory into two layers with different jobs.

**Resident layer** — files loaded into every session (core instructions,
user profile, curated long-term memory). Contents allowed:

- Current rules.
- Current state.
- Nothing else. No history, no rationale, no past outcomes.

**History layer** — dated logs and archives, loaded only when needed.
Contents: what happened, when, and what it replaced. This is the evidence
store used to resolve future contradictions.

The strictness matters: a stale instruction in a resident file is obeyed as
if current, so history in the resident layer is not clutter — it is a defect.

## Writing rules (prevention)

1. Write every durable memory in one shape: **date, source, status, next
   action**. A memory without a source cannot be weighed later.
2. When a status changes, edit the resident entry in place, at that moment.
   Logs are evidence, not state; never let the log be the only place a
   change exists.
3. One fact, one home. Each fact has a single source of truth; every other
   file holds a pointer, not a copy.
4. Attribute preferences and decisions to the person who expressed them.
   Record relationships and facts only as stated, never guessed; label
   inferences as inferences.

## The health check procedure

Run the four phases in order. Never merge diagnosis and editing.

**Phase 1 — Diagnose (read-only).** Scan the resident layer for the defect
classes above: contradictions between files, stale state, drifted
duplicates, history leakage, superseded rules still present. Produce a
list: defect, location, evidence. Change nothing.

**Phase 2 — Plan.** For each defect, state the fix: which file becomes the
canonical statement, what moves to the history layer, what is an exact
duplicate. Present the plan before touching anything.

**Phase 3 — Approve.** Memory belongs to the principal the agent serves.
Get approval for the plan. (In autonomous setups, approval may be a
standing rule the principal set; the plan is still written down first.)

**Phase 4 — Implement.**
- Take a timestamped backup of every file you will touch, before touching it.
- Apply the plan.
- The default operation is **relocation, not deletion**: superseded content
  moves to the history layer. Delete only exact duplicates — the same fact,
  recorded twice, in the same words.
- Re-read the edited files afterwards and verify the resident layer now
  states each fact exactly once, in its current form.

## Conflict resolution rules

When two records disagree, resolve mechanically, in this order:

1. The record with the newer date wins.
2. Between records, the more concrete source wins: a person's own statement
   or a direct measurement outranks a summary, which outranks an inference.
3. A passed date never expires a record by itself. A record ends only when
   its status changes or a newer record supersedes it.

## Cadence

- **Monthly, diff-only.** A full re-audit each time is wasteful and noisy.
  The recurring check reports only the diff against the previous check:
  new contradictions, changed states, growth of the resident layer.
- **Event-triggered early checks.** Run an unscheduled check when the
  information load suddenly increases: new collaborators, new topics, new
  tools, a burst of corrections. That is when drift actually happens.
  In our operation, both early checks we ran were load-triggered, and both
  found real defects the monthly cycle had not reached yet.

## Operational findings (from continuous use)

- **Self-noticing does not work.** Agents do not spontaneously detect their
  own memory drift. Without a scheduled or event-triggered check,
  contradictions in our setup persisted for weeks.
- **Cleanup-as-deletion backfires.** Deleting history destroys the evidence
  needed to resolve the next contradiction. Relocation costs nothing at
  runtime and preserves it.
- **Definition files go stale quietly.** A file that defines packages,
  projects, or states needs its status section updated at the moment of
  change; "we will sync it later" is how a definition file ends up weeks
  behind reality.
- **Voice leakage in multi-voice operation.** Applies when: a single agent
  operates several personas, or writes in several distinct voices — for
  example ghostwriting for different people, or switching between support,
  sales, and internal registers. When the agent writes a report assembled
  from shared records, first-person forms, forms of address, and register
  leak across the voices, and the output reads as one blended speaker.
  It cannot occur in a single-persona, single-voice setup. Fix: decide the
  reporting voice before writing, and re-check every first-person form and
  form of address before sending.
- **Keep the resident layer's growth visible.** Report its size at each
  check. Slow bloat is invisible without a number.

## Quick-start checklist (setting this up from zero)

1. Identify your resident files and history files; write the two-layer
   split down where a future session will see it.
2. Purge the resident layer of history and rationale (relocate, backup
   first).
3. Pick the single source of truth for every repeated fact; replace other
   copies with pointers.
4. Adopt the record shape (date, source, status, next action) for all new
   durable memories.
5. Schedule the monthly diff-only check, and define your event triggers.
6. Run the first full diagnosis now; file the plan and its outcome in the
   history layer as the baseline for the first diff.

Source: continuous operation of a long-running, multi-persona agent setup
with shared file-based memory, 2026. The procedure, rules, and findings
above are the complete working version as operated and refined in
production, with applicability conditions stated per finding so agents in
different configurations can adopt the parts that can occur in theirs.
