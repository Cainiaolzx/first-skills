---
name: make-knowledge-cards
description: Convert pasted articles or local Markdown (.md) / plain-text (.txt) files into 5-8 focused knowledge cards. Each card contains a title, core knowledge, a concise explanation, and an example or self-test question. Use when the user wants to turn an article, blog post, documentation excerpt, or reading material into review/study cards, concise learning notes, or self-test questions. Not for web scraping, PDF files, Anki import, or GUI-based card builders.
---

# Make Knowledge Cards

## Overview

Turn source text into 5-8 knowledge cards for study and review. One card covers exactly one knowledge point. Work only from the information the source actually contains.

## Input

- Pasted text: use it directly as the source.
- Local file: read the file first (a `.md` or `.txt` file the user points to), then extract from its content.
- Unsupported: URLs/web pages, PDFs, images, Anki export, and GUI card builders. If the user asks for these, decline and explain the skill only handles pasted text and local `.md`/`.txt` files.

## Workflow

1. Read and understand the full source before selecting anything.
2. List the genuinely important knowledge points: key claims, concepts, principles, findings, definitions, or procedures. Ignore padding, repeated restatements, anecdotes without a point, and meta commentary.
3. Deduplicate: merge points that convey the same idea; drop weaker restatements.
4. Keep the 5-8 most important points. If the source supports fewer than 5, output the honest number (even 1-4); never pad. If it supports more than 8, keep only the most important 8.
5. Write one card per point, then output them in the same language as the source article (a Chinese article produces Chinese cards).

## Card Format

For each card, emit a Markdown block with exactly these four fields:

```
### Card N: <Short title capturing the one point>

- 核心知识: One or two sentences stating the point precisely as the source presents it.
- 简明解释: A 2-4 sentence plain-language explanation that stays faithful to the source.
- 例子或自测: A concrete example from the article, or a self-test question answerable from this card.
```

Use field labels matching the source language (Chinese: 核心知识 / 简明解释 / 例子或自测; English: Core knowledge / Explanation / Example or self-check). Number cards 1 to N and prefix the output with a heading using the source title when known.

## Quality Rules

- One card, one knowledge point: never merge unrelated points into a card, and never split one point across cards.
- A claim and its supporting reasons are one point: do not split a single claim's reasoning chain into separate cards just to reach a higher count.
- Never invent facts, numbers, names, or claims that are not in the source.
- If the source is too thin to produce 5 cards, say so and deliver fewer; do not force quantity. Very short sources (a few sentences) typically support only 1-3 cards.
- If a point has no supportable example, provide a self-test question derived strictly from the card content; do not fabricate an example.
- If the source cannot support even one real knowledge point, state that no cards can be made and do not fabricate content.
- Prefer precision over volume: cutting a weak or duplicate point is always better than padding.
