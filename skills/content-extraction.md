---
type: skill
id: content-extraction
title: Content Extraction
description: "Extracts the central arguments, supporting evidence, and specialist terminology from the book text supplied"
tags: [Production, Academic, Reading]
connections:
  - target: llm-service
    type: runs_on
  - target: effective-summarisation-guide
    type: references
metadata:
  estimated_duration: "3-8 minutes"
  avg_tokens: 5000
---

## Capability

Reads the book text supplied for a run — the whole book, or one section the author labels — and extracts the material a summary is built from: what the author argues, what evidence they offer, and what specialist terms they introduce.

**This skill does not detect or split chapters.** It processes the text it is given, in one pass, and labels the result with the section label supplied. Splitting a book into chapters for per-chapter processing would need a loop over a list of chunks, and nothing in the engine can turn a book's text into such a list today — see GH#1411.

## Processing Approach

### Argument Extraction

1. State each central claim the author makes in this text, one sentence each
2. Record the evidence offered for each claim, and its kind — data, citation, anecdote, authority
3. Note where a claim is asserted without support

### Terminology

1. List the specialist terms the author introduces or leans on
2. Give the author's own working definition, not a dictionary one

### Output Structure

Prose under clear headings: central arguments, supporting evidence, key terms and definitions — the building blocks Stage 2 compiles.

## When to Use

- Before the synthesis step, to extract what the summary will be built from
- When you have one section or the whole text and want its arguments and terminology isolated
- Not for establishing a book's structure; it does not produce an outline

## Constraints

- Expects text input, not scanned images — OCR should be done beforehand
- Cannot detect visual elements (charts, diagrams, tables) from plain text
- Works best with non-fiction and structured academic texts, where arguments and evidence are stated explicitly
