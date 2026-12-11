---
name: event-transcript-curation
description: Clean raw ASR event transcripts, align embedded slides, compile structured Word (.docx) compilations with native yellow highlights on novel/contrarian insights and key Q&As, and curate high-signal Xiaohongshu (小红书) Q&A and highlight cards while preserving the speaker's original wording. Use whenever the user provides raw event, lecture, campus talk, or panel transcripts for cleanup, organization, .docx compilation, in-document highlighting, or social media highlight and Q&A extraction (文字稿转写整理、演讲实录汇编、文档内高亮重点观点与QA、小红书观点与QA卡片).
---

# event-transcript-curation

## Summary

A streamlined workflow that transforms raw, noisy ASR event transcripts (`.docx` or `.txt`, with or without embedded slide images) into a single clean, structured `.docx` compilation (without a static TOC, ready for Feishu Docs import) with native yellow highlights (`WD_COLOR_INDEX.YELLOW`) on novel/contrarian insights and standout Q&As, plus optional Xiaohongshu (小红书) highlight and Q&A cards without distorting the speaker's original voice.

## When to Use

Use this skill when the user wants to:

* Clean and structure raw ASR transcripts from talks, panels, fireside chats, or campus events (去除口癖、修正同音错别字、还原发言人).

* Compile multi-session transcripts into a single formatted `.docx` document, optionally preserving or re-embedding PPT slide images.

* Highlight novel, previously unmentioned, contrarian viewpoints and high-signal Q&As directly inside the generated `.docx` (and/or summarize them in chat).

* Curate high-signal insights and Q&A pairs for social media (such as Xiaohongshu图文卡片) tailored to a specific audience.

## Steps

### Stage 1: Raw Transcript Parsing and ASR Cleanup

1. Inspect the source file or pasted text to identify session boundaries, speaker turns, and any embedded images (such as PPT slides).

2. Clean mechanical ASR noise while strictly preserving the speaker's original wording and tone:

   * Remove timestamps, system markers, and verbal fillers (`嗯`、`啊`、`就是`、`然后`、`那个`) when they add no meaning.

   * Strip irrelevant post-event background mic chatter or logistics remarks.

   * Resolve generic speaker labels (`发言人 1`、`发言人 2`) and misheard speaker names to actual speaker names using session context, introductions, or slide headers.

   * Fix phonetic ASR typos (technical terms, company/product names, and person names) using context, because ASR errors on domain vocabulary break reader trust.

   * Do not rewrite colloquial expressions into generic formal prose; authentic spoken cadence is the core value of an event transcript.

### Stage 2: Single-Document Compilation and In-Document Highlighting (`.docx`)

By default, produce **one** unified `.docx` compilation rather than splitting Q&A into a separate `.docx` file (create a standalone Q&A `.docx` only if the user explicitly asks for a separate file), and **omit a static Table of Contents (`toc: false`)** since documents are typically imported into Feishu Docs (`飞书云文档`) which provides its own outline navigation:

1. Organize the cleaned text into a clear hierarchy: Event or Venue -> Session or Speaker -> Thematic Subtopics, `圆桌对谈`, and `现场提问互动（Q&A）`.

2. Add a concise 1-2 sentence lead-in (`本节导读`) before major sections so readers can scan long transcripts quickly.

3. If the source contains slide images, extract them and re-embed each slide at its matching spoken section rather than dumping them at the end.

4. **Highlight high-signal viewpoints and Q&As directly inside the `.docx`:**

   * Select insights and Q&As that offer **novel, previously unmentioned, or contrarian perspectives** (surprising data, sharp mental models, candid trade-offs) rather than generic platitudes.

   * Apply native Word yellow highlighting (`WD_COLOR_INDEX.YELLOW`) to the exact target paragraphs in the `.docx`, so editors can view and toggle highlights directly in Word or Feishu Docs.

5. Compile with clean typography, running headers/footers, and zero trailing <50-word orphan pages, then visually inspect rendered pages (including highlighted pages) before presenting the file.

### Stage 3: Social Media Highlight and Q&A Curation (Optional)

When extracting shareable cards (such as Xiaohongshu图文) for a target audience:

1. Separate **Q&A cards** from **non-Q&A highlight cards** (`观点提炼 + 对照原文`) unless the user asks to mix them.

2. Apply strict card-editing rules for readability and fidelity:

   * **Non-second-person questions:** Rewrite Q&A card titles/questions into third-person or general framing (avoid `您` or `你`), because social media readers engage better with universal questions than direct transcripts of an MC addressing a guest.

   * **Extractive trimming over paraphrasing:** Condense answers by cutting repetition and tangents while keeping the speaker's exact phrases (`尽量不改变原有措辞`).

   * **Card length budget:** Target ~150-200 Chinese characters per card so the text fits cleanly on a single mobile image card without cramped typography.

   * **Split multi-part questions:** If an audience question or ASR block bundles two distinct topics, split them into separate single-focus cards and untangle garbled ASR phrasing in the question so the core tension is immediately clear.

   * **Format for non-Q&A highlights:** Present a sharp 1-sentence thesis (`观点提炼`) paired with the lightly trimmed verbatim quote (`对照原文`) and speaker attribution.

## Gotchas

* **Do not add a static Table of Contents by default:** Set `toc: false` unless the user explicitly asks for a TOC, because importing `.docx` into Feishu Docs (`飞书云文档`) already generates an interactive outline.

* **Do not create unrequested separate Q&A files:** Keep Q&A inside the main cleaned `.docx` by default and use in-document yellow highlighting instead of generating a second `.docx`, unless the user explicitly asks for a separate Q&A file.

* **Over-polishing destroys voice:** Rewriting spoken insights into textbook prose makes founders and researchers sound generic. Always prefer deleting filler over substituting new words.

* **Unresolved multi-part Q&As:** Raw audience questions often meander or combine two unrelated asks. Untangle the question cleanly before drafting the answer card.

* **Second-person leakage:** Prompts pasted from live transcripts almost always contain `你`/`您` ("你怎么看...", "请问您..."). Always convert these to neutral framing ("创业者如何面对...", "为什么...") in Q&A cards.

* **Oversized cards:** Exceeding ~220 Chinese characters makes single-image social cards hard to read on mobile; split or trim further rather than shrinking font size.
