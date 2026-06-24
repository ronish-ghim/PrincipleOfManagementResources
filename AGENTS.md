# PoM — Principles of Management (MGT411)

Academic notes repo for TU BSc CSIT Semester VII. No build system, CI, tests, or linters — pure markdown.

## Layout

| Path | Purpose |
|------|---------|
| `syllabus.md` | Canonical unit contents & hour allocations — verify notes against this |
| `plan.md` | Template, source maps, content rules, implementation order — read first |
| `Mohan_sir_notes/` | 14 PDF source files |
| `Notes/` | 16 generated markdown files (12 units + toc, glossary, mindmap, cheatsheet) |

## Source → Unit Mapping

| Unit | Source PDFs |
|------|-------------|
| 1 | `Unit - 1 The Nature of Organization.pdf` |
| 2 | `Unit - 2 Introduction to Management.pdf` + `Unit 1 Principles of Management.pdf` |
| 3 | `Unit - 3 Evolution of Management Thought.pdf` + `Unit 2 Perspectives of Management SC.pdf` |
| 4 | `Unit - 4 Environmental Context of Management.pdf` |
| 5 | `Unit 3 Planning.pdf` + `Problem Solving.pdf` |
| 6 | `unit 4 Organizing BCA.pdf` + `Mechanistic vs Organic Structure.pdf` |
| 7, 8, 9 | all split from `unit 5 Leading.pdf` (Leadership & Groups / Motivation / Communication sections) |
| 10 | `Unit 6 Controlling.pdf` |
| 11 | No dedicated PDF — derive from syllabus |
| 12 | `Unit - 12 Management Trends and Scenario in Nepal.pdf` |

## Workflow

1. Read `plan.md` first — template, source maps, implementation order.
2. Generate/update notes at `Notes/unit-XX-slug.md` following the template in `plan.md`.
3. Cross-reference the source PDFs above when extracting content.
4. After any unit change, update all 4 supplementaries: `toc.md`, `glossary.md`, `mindmap.md`, `cheatsheet.md`.

## Note Template (from plan.md)

```
# Unit X: Title  *(N Hrs.)*

## Syllabus Coverage
> (exact syllabus line from syllabus.md)

## Key Concepts / Main Topics [H2]
### Subtopic [H3]
- definitions, key points, examples/diagrams

## Summary Table (where applicable)
## Review Questions
## Key Terms (glossary table)
```

## Content Rules

- **Definitions** — blockquotes with attribution (`> "..." — Author`)
- **Key terms** — **bold** on first mention
- **No inline HTML** — pure markdown only
- **Nepal context** (Units 4, 12) — separate sections with local examples
- **Diagrams** — mermaid or ASCII; **Tables** — markdown for comparisons
- **Theories** — present as: concept → key proponents → main ideas → contributions → limitations

## Source PDF Quirks

- `unit 5 Leading.pdf` is the only multi-topic PDF — split by section across Units 7, 8, 9
- `Problem Solving.pdf` and `Mechanistic vs Organic Structure.pdf` are supplementary sub-topic PDFs for Units 5 and 6
- Unit 11 has no PDF source — derive content from syllabus and textbook
- 3 textbook PDFs at repo root (`Management - principles and practices`, `POM - Management-by-Ricky-W.-GRiffin.pdf`, `Principles Of Management`) are backup references, not primary sources
