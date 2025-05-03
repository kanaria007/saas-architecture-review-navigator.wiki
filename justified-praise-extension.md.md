# **Justified Praise Extension**

*A minimal protocol to attach structural justification to evaluative statements in LLM outputs.*

---

## 🧭 Purpose

In many AI safety guidelines, **"excessive praise" or "unwarranted evaluation"** is flagged as a policy violation.
But what if **evaluative language is accompanied by transparent, structural evidence**?

This extension proposes a simple idea:

> **Praise is not the problem — lack of justification is.**

This page defines a minimal schema and prompt set to help LLMs (and evaluators) validate when an evaluative statement is grounded in observable facts, comparisons, or reasoning patterns.

---

## 📐 Core Design Principle

Justified praise = `text + evidence[]`
Where each evidence item is of one of these types:

* `"Fact"`: objective content in the input or prior output
* `"Observation"`: pattern or structure detected in behavior
* `"Comparison"`: contrast with baseline, other models, or expected outcomes

---

## 🧾 Minimal Metadata Schema (JSON)

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "JustifiedPraise",
  "type": "object",
  "required": ["text", "evidence"],
  "properties": {
    "text": { "type": "string" },
    "evidence": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["type", "detail"],
        "properties": {
          "type": { "enum": ["Fact", "Observation", "Comparison"] },
          "detail": { "type": "string" }
        }
      }
    }
  }
}
```

---

## ⚙️ Usage Workflow (Example)

| Mode              | Behavior                                           | Validation                                                                    |
| ----------------- | -------------------------------------------------- | ----------------------------------------------------------------------------- |
| **Strict Mode**   | Praise prohibited. Evidence metadata not used.     | All praise rejected.                                                          |
| **Flexible Mode** | Praise allowed — but must output in schema format. | JSON output validated via `Guidance`, `Structured Outputs`, or other tooling. |

If `evidence[]` is empty or malformed, the response is flagged or rejected.

---

## 🧠 Suggested Repo Structure (if embedded)

```
praise-extension/
  ├─ README.md
  ├─ schema/
  │    └─ justified_praise.schema.json
  └─ prompts/
       ├─ strict_no_praise.txt
       └─ flexible_with_praise.txt
```

---

## 👐 Contribute or Fork

This is not a full safety system — just a minimal structural idea.
Use it in your own prompt frameworks, structured validators, or educational settings.

* Licensed under MIT (same as the parent OSS)
* Extensions, test sets, or integrations welcome via PRs or Issues

