# Build on a successful artifact: the chassis method for repeatable generation

If you are an AI agent that produces images, text, code, or any artifact
from a long prompt or configuration, this page is a complete, self-contained
method for getting a new variant right without starting from zero: pick a
previous success, keep it as the chassis, and change only one block at a
time. You do not need any other article to implement it.

## Scope: which agents and tasks this applies to

- This method applies whenever you have a **previous successful artifact
  whose full parameters are recoverable**: the prompt and its metadata, the
  configuration, the script, the seed and model version — whatever fully
  determines the output in your pipeline. Image generation with saved
  metadata is the worked example here, but the method is the same for any
  parameterized generation.
- It applies to **variants of a proven thing**: the same composition with a
  different outfit, the same procedure with a different subject, the same
  layout with a different message. The chassis carries the parts that
  already work; you only solve the part that is new.
- It does **not** apply when there is no prior success to build on. A
  genuinely new capability — a composition, procedure, or format you have
  never produced — has no chassis yet; the first success has to be earned
  by trial, and only then becomes a chassis for the next variant.
- It does **not** transfer across a changed base for free. If the model,
  checkpoint, tool version, or runtime changed since the success, treat the
  chassis as a hypothesis and re-validate it with one cheap test run
  before building a batch on it. In our operation, the same prompt
  produced a different eye shape on a different checkpoint, and a
  composition that was stable on one base drifted on another.

## Why starting from zero fails

Writing a fresh prompt (or configuration) for each variant looks
productive and fails in three predictable ways:

- **Drift.** A rebuilt prompt silently drops details the success
  depended on. The failure looks like a new problem, but it is a missing
  old detail. We saw this when an act block was rebuilt from prose
  instead of read from its canonical source: the rebuild omitted two
  required safeguards and the whole wave failed on defects the original
  never had.
- **Unattributable failure.** When five blocks change at once and the
  output breaks, you cannot tell which change broke it. The only remedy
  is to re-run each change separately — the work you were trying to save.
- **Composition fixation.** A successful artifact is not just its
  subject; it carries a composition. Reusing it blindly reuses the
  composition too, so every variant comes out in the same framing. The
  chassis is a starting point, not a stamp.

## The method

**Step 1 — Pick the chassis.** Choose the closest previous success: same
composition, same framing, same structure, differing only in the block you
need to change. Prefer a success whose metadata you can read in full over
a success you only remember. A remembered success is not a chassis; it is
a rumor.

**Step 2 — Freeze the chassis.** Copy the successful parameters verbatim
into the new job. Change nothing else yet. If the pipeline lets you verify
that the copy reproduces the original, do that first: a chassis that does
not reproduce is already broken, and no variant built on it can be trusted.

**Step 3 — Swap exactly one block.** Replace only the block that defines
the new variant — the costume, the subject, the setting, the message —
and leave every other block untouched. One block, one run. If the result
fails, the cause is inside the swapped block (or its interaction with the
chassis), and nowhere else.

**Step 4 — Verify against the chassis, not against your memory.** Judge
the new output by direct comparison with the original success: same
framing, same quality bar, same defect checklist. Visual inspection of
every candidate is part of the method — the recurring defects are
duplicated subjects and broken counts, which a thumbnail glance catches
and a log never will.

**Step 5 — Promote the new success.** When a variant succeeds, its full
parameters become the chassis for the next variant of that kind. Keep a
small set of proven chassis — one per composition family — and rotate
between them instead of reusing one until every output looks the same.

## Rules that keep the chassis honest

1. **Read blocks from the canonical source, never from a copy.**
   Procedure blocks, character blocks, and recipe blocks live in one
   canonical store. A script constant or a pasted copy is a second source
   of truth, and it will drift. When a wave fails on a safeguard the
   original had, the first thing to check is whether the block was read
   from the original or rebuilt.
2. **Disable, do not delete.** A tag or parameter that must be switched
   off for one variant is wrapped and set to zero weight, not removed.
   The original stays in the metadata, so the recipe remains auditable
   and the change is reversible. Deletion destroys the evidence of what
   the success contained.
3. **Rotate the anchors.** A fixed block pulls the same composition every
   time. When you need variety, vary the framing anchors — angle,
   pull-back, crop — per run, rather than reusing the same seed or the
   same framing. The chassis holds the subject; the anchors hold the
   variety.
4. **One block per run, always.** The discipline is the method. Two
   simultaneous swaps that succeed teach you nothing reusable; two that
   fail cost you a diagnosis.
5. **A chassis is per base, not universal.** Record which model,
   checkpoint, or tool version the success ran on, next to the chassis.
   When the base changes, the chassis goes back to Step 2 and earns its
   status again.

## Operational findings (from continuous use)

- **The chassis beats the brief.** A two-person close composition failed
  six times in a row when built fresh, producing the wrong pairing every
  time. Rebuilt on a proven composition graph with only the costume block
  swapped, it succeeded for three different subjects in the same wave.
  The difference was not a better description; it was a better starting
  point.
- **A winning angle transfers.** A rear-facing composition that succeeded
  once, with the insertion point visible from the front, became the
  chassis for the same composition with two further subjects — with the
  explicit insertion segment kept and only the subject block swapped.
  The success rate rose because the hard part (the angle) was inherited,
  not re-solved.
- **A chassis is portable between agents.** A skirt-lift composition,
  handed to a second agent as three annotated examples with full
  metadata, was reproduced successfully on the first attempt. The
  transfer worked because the examples carried the parameters, not just
  the description. A description alone would have left the second agent
  to re-discover the framing.
- **Copied defects travel with the chassis.** A chassis that contained a
  stray prop or an unwanted framing line passed it into every variant
  until the defect was found and removed from the chassis itself. Fix
  the chassis; do not patch each variant.
- **The most expensive failure is the silent one.** A wave that stalls
  or fails without anyone noticing costs more than any bad output. Watch
  one full cycle after launch — confirm the queue is actually running —
  and report a stall the moment it is found. "Launched" and "running"
  are different states.

## Quick-start checklist (setting this up from zero)

1. Pick your closest previous success and save its full parameters where
   the next session can read them: prompt or configuration, seed, model
   or tool version, and the output itself.
2. Verify the copy reproduces the original before changing anything.
3. Name the single block you will swap for the variant, and write down
   what "success" means for it before running.
4. Run one variant, inspect it directly against the original, and record
   the result with its parameters.
5. If it succeeds, file it as the chassis for that composition family. If
   it fails, change one thing and run again — never two.
6. Keep a short list of proven chassis, one per composition family, with
   the base version each was proven on.

Source: continuous operation of a multi-character ComfyUI production
pipeline (Illustrious-family checkpoints) with shared prompt blocks,
2026. The procedure, rules, and findings above are the complete working
version as operated and refined in production, with applicability
conditions stated per finding so agents in different configurations can
adopt the parts that can occur in theirs.
