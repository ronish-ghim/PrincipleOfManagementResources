# PoM — Principles of Management (MGT411)

Academic notes repo for TU BSc CSIT Semester VII.

## Layout

- `plan.md` — blueprint for note generation (template, source map, rules)
- `syllabus.md` — official TU syllabus (unit contents, hours); verify generated notes against this
- `Mohan_sir_notes/` — PDF source material (14 PDFs)
- `Notes/` — generated markdown output (16 files)

## Workflow

1. Read `plan.md` first — it maps every unit to its source PDF(s) and defines the template.
2. Generate/update notes in `Notes/unit-XX-*.md` following the template in `plan.md`.
3. Cross-reference source PDFs: Units 7,8,9 all split from `unit 5 Leading.pdf`; Units 2 and 3 draw from multiple PDFs.
4. Update supplementary files in `Notes/` after unit changes: `toc.md`, `glossary.md`, `mindmap.md`, `cheatsheet.md`.

## Content Rules (from plan.md)

- Definitions as blockquotes with attribution (`> "..." — Author`)
- Bold key terms on first mention
- No inline HTML — pure markdown only
- Nepal context (Units 4, 12) in separate sections with local examples
- Use mermaid/ASCII for diagrams, markdown tables for comparisons

## Key Files

| File | Purpose |
|------|---------|
| `syllabus.md` | Canonical unit contents & hour allocations |
| `plan.md` | Template, source maps, content rules, implementation order |
| `Notes/toc.md` | Table of contents linking all unit notes |
| `Notes/cheatsheet.md` | Quick reference per unit |
| `Notes/glossary.md` | Key terms glossary |
| `Notes/mindmap.md` | Concept mind map |

No build system, package manager, CI, tests, or linters.
