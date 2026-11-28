# Release Notes

## v1.1.29
GH#1335 / GH#1410 — this pipeline does NOT produce chapter breakdowns, and it stops saying it does. Read this if you came here for them.

WHAT CHANGED FOR YOU. The summary is built from the key ideas extracted from the text you supply — the central arguments, the evidence for them, and the specialist terms — and it gives you a book overview, an executive summary, thematic analysis, critical evaluation, key takeaways and a glossary. It does not give you a per-chapter breakdown.

YOU WERE NEVER ACTUALLY GETTING ONE. The final prompt asked for a chapter-by-chapter breakdown and labelled its input "Chapter Summaries", but the step feeding it produces the key ideas of whatever single text was supplied — not a set of chapter summaries. So the per-chapter structure was being invented from material that was not per-chapter. Thirteen separate places promised chapter breakdowns — the catalogue description, the workflow description, the stage prose, the outputs table, a skill description, an input example, a reference document and the final prompt itself — and all thirteen are corrected.

WHAT WOULD MAKE CHAPTER BREAKDOWNS REAL, and it is tracked. The stage needs to run once per chapter, which needs a loop over a list of chapters. The engine has the loop (`for_each`); what is missing is any way to turn a book's text into that list — `text-split` divides text but returns lines, and the loop requires a JSON array. GH#1411 requests that one missing transform. GH#1404 holds the per-chapter prompt, which is still in the package and still importable.

ALSO IN THIS VERSION: the Stage 2 claim that nothing ran was removed, and the final prompt's input is now bound explicitly rather than taken from whichever step happened to run before it. This package now contains no positional step reference at all.

THE PER-CHAPTER PROMPT HAS BEEN REMOVED, AND IT IS NOT ABANDONED. `summarise-chapter` shipped in this package and no workflow could invoke it, which refused every publish — so the fifteen corrections above could not reach you while it stayed. It is recorded in full on GH#1404 with the condition for bringing it back: when the missing transform lands (GH#1411), it returns with a slot for the chapter text, which it never had, wired as a loop body beside `extract-key-ideas` — which is already written as one. The stage is not built. It is waiting on one engine primitive, and the alternative was leaving this package telling you it did something it does not.

A note for anyone editing it: a leading insertion is never local — the step that was first has properties that only held because it was first. Two sibling packages hit that this week.

---

Original v1.1.29 note:
GH#1335 — stop promising a chapter-by-chapter stage the pipeline cannot run.

The workflow documented "Stage 2: Chapter-Level Summarization" and said "each chapter or major section is processed individually using the summarise-chapter prompt", listing five outputs it would produce. Nothing invoked that prompt, so a reader was told the book is summarised chapter by chapter and it was not. The claim is removed and the remaining stage renumbered.

THE PROMPT IS KEPT AND REMAINS IMPORTABLE. It is substantive — six structured output sections, five declared inputs — and it was maintained after it was written rather than abandoned. What blocks it is a capability, not an authoring choice: its inputs are the book and chapter titles, with NO slot for the chapter text it is meant to summarise, and "processed individually" per chapter is an iteration the execution block cannot express. GH#1404 carries that gap. Anyone wanting the prompt can import it directly; the pipeline simply does not claim to run it.

KNOWN REMAINING GAP, recorded rather than fixed here: the prose documents two stages while the execution block runs four steps, so citation extraction and language polish run without being documented. That is the same mismatch in the opposite direction and it is not this change.

## v1.1.28
GH#845 — republish with American English (en-US) content, completing the source-only GH#805 flip that never reached the Hub. Copy only — no functional or behaviour change.

## v1.1.27
GH#745 — declare per-step `output: {name, type}` on every execution step (key_ideas/list, summary/text, citations/list, polished_summary/text). Lights up the #744 rich flow-map with named, typed outputs. Content-only; no bindings or logic changes.

## v1.1.26
Fix-forward after Row 3b v1.1.25 publish failure. The v1.1.25 per-skrpt CI's "Register version with Hub API" step failed because the consumer's source `manifest.id` (b700d0f2…) did not match the D1 catalog row's id (3afa2e9c…) — a legacy drift from before Action 6 (`0bcc5ae0`) made publish-skrpt.mjs Step 2 INSERT use `manifest.id` for the D1 id column. v1.1.26 reconciles the source `manifest.id` to the catalog authoritative value (Row-5-equivalent for consumers) and republishes. Per Adj-1: no re-tag of v1.1.25; the orphaned GitHub release artefact stays inert (no D1 versions row, no consumer pinned it).

## v1.1.25
GH#645 Row 3b — migrate to K-037 dep-referenced schema. Strip 12 inline shared-content files and declare 12 hub-shared deps (UUID id + slug name + version + checksum from `gen-dep-checksums.mjs`). Internal slug references rewritten for E2 rename/mirror-drop pair(s): summary-synthesis→synthesise-book-summary. Closes pre-Step-3 inline-vendoring for this bundle.

## v1.1.24
Wave 2: re-signed with canonical engine signing pipeline.

## v1.1.23
Tags migrated inline into manifest (GH#586). tags.yaml retired.

## v1.1.22
Bundle re-signed with canonical engine signing pipeline (Wave 2 migration).

## v1.1.21
Signature fix — RELEASE_NOTES.md now included in integrity checksum.

## v1.1.20
Initial catalog release with full structural and content-quality validation. All scanner checks pass.
