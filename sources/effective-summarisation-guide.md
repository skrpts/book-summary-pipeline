---
type: source
id: effective-summarisation-guide
title: Effective Summarization Guide
description: "Reference material on academic summarization techniques and best practices"
tags: [Production, Academic, Learning]
connections: []
---

## Purpose

Provides grounding for the pipeline's summarization approach. The techniques below inform how the skills and prompts handle book content.

## Summarization Principles

### The SQ3R Method

A structured reading approach that maps well to AI-assisted summarization:

1. **Survey** — Skim headings, subheadings, and structure before reading in depth. The content-extraction skill works on whichever text you supply, so survey the book yourself and feed sections in deliberately.
2. **Question** — Formulate questions that each section should answer. The extract-key-ideas prompt uses this framing.
3. **Read** — Process the text with those questions in mind.
4. **Recite** — Summarize each section in your own words. Run the pipeline once per section to do this; it does not split the book for you.
5. **Review** — Synthesize across sections and check understanding. The final synthesis stage handles this.

### Bloom's Taxonomy and Summary Depth

Different summary depths map to different cognitive levels:

- **Brief** (Remember/Understand): What are the main facts and ideas?
- **Standard** (Analyze/Apply): How do the ideas connect, and what patterns emerge?
- **Detailed** (Evaluate/Create): What is the quality of the arguments, and what are the implications?

### Common Summarization Pitfalls

- **Over-generalisation:** Stating "the author discusses X" without capturing what they actually say about it. The prompts explicitly ask for argument content, not just topic labels.
- **Missing the thesis:** Summarizing each chapter independently without tracking the book's overarching argument. The synthesis skill addresses this with thematic analysis across whatever material you supply.
- **Uncritical acceptance:** Summarizing what the author claims without noting weak evidence or unstated assumptions. The critical evaluation section counters this.
- **Quote overload:** Substituting direct quotes for genuine understanding. The prompts require context around any quote rather than quotes alone.

## Academic Referencing

When using summaries in essays or assignments, students should always cite the original book, not the summary. The pipeline includes page/section references where possible to make this easier.
