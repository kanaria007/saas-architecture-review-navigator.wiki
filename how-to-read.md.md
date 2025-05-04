# How to Read Structured Design Docs — and Why It Matters

## 🛠 How to Use This Page

This page is for readers who want to go beyond consuming `.md` files — and start reasoning through them.

It has two parts:

- **Simplified version (for B1–B2 readers)** — beginner-friendly, short sentences
- **Advanced version** — full structure, abstraction, and LLM reasoning context

You can use this page to:

- Teach AI tools to read structured documentation correctly
- Align human and machine review habits
- Explore how “reading” becomes an act of design

Read it in any order. Jump between sections.  
The structure is there to support reflection — not to constrain it.

---

**A simpler guide to `.md` documents with built-in structure and thinking flow**

---

> Good design documents are not just about what they say — but how they are meant to be read.

This article explains how structured `.md` files in the Architecture Navigator are more than plain text. They include their own way of teaching how to read them. This is useful for both humans and AI tools.

---

## Why Reading Matters in Design

Many technical documents are just read quickly — find a tip, skip the rest.

But here, reading is different. These files help with big design questions. They are:

- Not step-by-step guides
- Not just one correct path
- Not for reading once and forgetting

Each file is like a small design tool — it helps you think better.

---

## Why These Docs Are Not Easy

### **1. Two layers for thinking**

- `Structure` = clean idea view
- `DeepDive` = hard problems, tradeoffs

### **2. 13 topic groups**

- Like folders, but not a strict order

### **3. Cross-links, not a table of contents**

- You move from idea to idea, not page to page

### **4. Structure is meaning**

- Headings like FAQ or Principle are part of the logic

---

## How to Read These Docs (Modes)

This project gives you two reading modes:

### **Strict Mode**

- No summaries
- Use only real `.md` files
- Best for careful reviews or audits

### **Flexible Mode**

- Reasoning and examples allowed
- Best for learning, teaching, or exploring

Also, every file uses the same format:

- Clear sections (FAQ, Design Principle, Related)
- Tags that explain what kind of thinking the file supports

---

## Design Tip

> The way a document is written teaches how it should be read.

If you ignore that — the message may be lost.

Reading is not just taking in words. It's part of how design knowledge flows. Like computers need correct message decoding, structured docs need correct reading too.

---

## Helpful Files

- [`structured-reading.md`](https://github.com/kanaria007/saas-architecture-review-navigator/blob/main/docs/ai-guidance/structured-reading.md) — Reading grammar guide
- [`gpt-reading-control.md`](https://github.com/kanaria007/saas-architecture-review-navigator/blob/main/docs/ai-guidance/tools/gpt-reading-control.md) — Alignment protocol for AI models
- [`strict.md`](https://github.com/kanaria007/saas-architecture-review-navigator/blob/main/docs/ai-guidance/tools/strict.md) — Deterministic query design
- [`human/growth-framework-design.md`](https://github.com/kanaria007/saas-architecture-review-navigator/blob/main/docs/en/categories/human/growth-framework-design.md) — Growth as system design

---

## Final Thought

We often ask: *Is this document easy to read?*

But the real question is: *Was it designed to be understood?*

Clear writing is good. But better is writing with a clear way to read it.

**In design, reading is not passive. Reading is part of the work.**

---

# Appendix: Advanced Version

## Structural Reading as a Design Lens

**How `.md` files can teach their own grammar — and why reading is part of architecture**

> Most documentation is written to be read. But structured documents must also teach how they should be read.

This article explores how structured `.md` documents — like those in the Architecture Navigator — are more than information containers. They embed their own *reading protocol*. This matters not just for AI, but for humans doing design work.

## Why Reading Is Part of Design

In most software projects, documents are consumed quickly. People search for answers, scan for tips, and skip the rest.

But in structured architecture documents, that approach fails.

Each `.md` file in this system is a *design perspective*, not a tutorial. It contains a question, a pattern, a principle — and it expects a reader to interpret it with context.

That means:

- There is no single path through the docs
- Each file is used differently in design, review, or postmortem
- Misreading a file may cause misunderstanding of the system

## Why These Docs Are Hard to Skim

### **1. Two layers, not one**

- `Structure` and `DeepDive` are not just short vs long versions.
- They are different ways of thinking: overview vs tradeoffs.

### **2. 13 categories that intersect**

- These are not a table of contents. They are filters for reasoning.

### **3. Links, not sequences**

- Files cross-link to each other. Readers need to explore.

### **4. Structure holds meaning**

- If you summarize the content, you may lose key logic built into the section headings.

## Embedded Reading Protocols

The navigator uses reading scaffolds to guide both humans and LLMs:

### **Strict Mode**

- No paraphrasing.
- No hallucination.
- File names must match reality.
  → Used in reviews and architectural QA.

### **Flexible Mode**

- Reasoning is permitted across lenses.
- Used in exploration, teaching, and postmortem synthesis.

Anchors: FAQ, Principle, Related

- Standardized headings allow predictable jumps and quick inference.

Tag Metadata

- Each file describes not just its topic — but its mental role in design thinking.

## Design Principle

> Structure isn’t just in the document.
> It’s in how the document is meant to be read.

If that reading protocol is violated —
no amount of writing quality will preserve the architectural insight.

The reader is part of the system.
Just as a distributed service needs correct message decoding,
a structured doc needs a grammar of interpretation.

## Related Perspectives

- [`structured-reading.md`](https://github.com/kanaria007/saas-architecture-review-navigator/blob/main/docs/ai-guidance/structured-reading.md) — Reading grammar guide
- [`gpt-reading-control.md`](https://github.com/kanaria007/saas-architecture-review-navigator/blob/main/docs/ai-guidance/tools/gpt-reading-control.md) — Alignment protocol for AI models
- [`strict.md`](https://github.com/kanaria007/saas-architecture-review-navigator/blob/main/docs/ai-guidance/tools/strict.md) — Deterministic query design
- [`human/growth-framework-design.md`](https://github.com/kanaria007/saas-architecture-review-navigator/blob/main/docs/en/categories/human/growth-framework-design.md) — Growth as system design

## Closing Insight

We often ask whether documents are “clear enough.”
But clarity isn't just about phrasing — it's about designed interpretability.

If we want readers — human or AI — to extract real design value,
we must architect not just what we say,
but how it is meant to be read.

Reading is no longer consumption.
In structured systems, reading is design.
