# Contributing Guide

Thank you for contributing to the Domain Knowledge Base. Follow this guide to keep content consistent and easy to navigate.

---

## File Naming

- Use `kebab-case` for all files and folders.
- Concept files: `<topic-name>.md` inside `concepts/`.
- Interview Q&A files: group by sub-topic, e.g. `regulatory-questions.md`.
- Case studies: `<company-or-scenario>-case-study.md`.

---

## Using Templates

Copy the appropriate template from [`_templates/`](_templates/) before creating a new file:

| What you're adding | Template |
|---|---|
| A new domain | `_templates/domain-overview.md` |
| A concept / deep-dive | `_templates/concept.md` |
| Interview Q&A | `_templates/interview-qa.md` |

---

## Domain Structure

Every domain follows this layout:

```
<domain-name>/
├── README.md          # Filled from domain-overview.md template
├── glossary.md        # Key terms, acronyms, definitions
├── concepts/          # One file per concept or sub-topic
├── case-studies/      # Real or anonymised examples
└── interview-qa/      # Common interview questions with model answers
```

---

## Content Quality Guidelines

- **Be concise.** Bullet points and tables beat prose where possible.
- **Cite sources.** Add a `## References` section for external links or standards docs.
- **Stay neutral.** Describe industry practice; avoid vendor-specific evangelism.
- **Interview answers** should follow the STAR or CAR structure where relevant.
- **Glossary entries** must include: term, definition, and the domain context it's used in.

---

## Branch & PR Workflow

1. Branch from `main` using `draft/<your-topic>`.
2. Add or edit files following the templates above.
3. Open a Pull Request with a short description of what you added or changed.
4. At least one review before merging to `main`.

---

## Quarterly Snapshots

At the end of each quarter, `main` is tagged `v<YYYY-MM>` to preserve a stable snapshot for reference.
