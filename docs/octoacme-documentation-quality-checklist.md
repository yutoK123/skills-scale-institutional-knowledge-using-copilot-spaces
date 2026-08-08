# OctoAcme — Documentation Quality Checklist

## Purpose
Provide a repeatable checklist to assess and maintain the quality of OctoAcme process documents. Use this checklist when creating new docs, reviewing existing ones, or running a quarterly documentation audit.

---

## When to Apply This Checklist

| Trigger | Frequency | Owner |
|---------|-----------|-------|
| New document created | At creation | Author |
| Existing doc updated | At update | Author |
| Process change impacts docs | As needed | PM |
| Quarterly documentation audit | Every 3 months | PM |

---

## Checklist

### 1. Accuracy & Completeness
- [ ] The document reflects current team practices (not aspirational-only).
- [ ] All referenced roles exist in [OctoAcme Personas](./octoacme-roles-and-personas.md).
- [ ] All referenced artifacts (templates, registers, checklists) exist and are linked.
- [ ] No broken internal links (`./` paths resolve to real files).
- [ ] Entry and exit criteria for the lifecycle phase are stated (where applicable).

### 2. Clarity & Usability
- [ ] The purpose of the document is stated in the first paragraph.
- [ ] Sections follow a logical order (context → steps → artifacts → related docs).
- [ ] Action items and decisions are expressed as imperative sentences ("Do X" not "X is done").
- [ ] Acronyms are defined on first use or linked to the overview/glossary.
- [ ] Checklists use `- [ ]` format so they are actionable in Markdown.

### 3. Ownership & Accountability
- [ ] Each major section or artifact has a named owner role (RACI reference or inline).
- [ ] It is clear who approves or signs off on the document itself.
- [ ] The document has a *Last reviewed* date (in the header or footer).

### 4. Cross-Document Consistency
- [ ] Terminology matches the [Project Management Overview](./octoacme-project-management-overview.md) (e.g., "sprint" vs. "iteration").
- [ ] Lifecycle phase names match the canonical phases in the overview.
- [ ] The document is listed in the [docs README](./README.md) index.
- [ ] The document links back to related docs in a "Related Documents" section.

### 5. Conciseness & Maintenance
- [ ] The document is as short as it can be while remaining complete.
- [ ] Duplicate content is replaced with a link to the authoritative source.
- [ ] Screenshots or examples are dated and reflect the current tooling.
- [ ] Stale sections are removed or marked `[DEPRECATED]` with a replacement link.

---

## Scoring Guide

Count checked items and divide by total items to get a completeness percentage.

| Score | Action |
|-------|--------|
| 100% | Document is publication-ready. |
| 80–99% | Fix remaining gaps before sharing broadly. |
| 60–79% | Significant gaps; schedule a doc-improvement spike. |
| < 60% | Do not use as the authoritative source; rebuild or retire. |

---

## Quarterly Audit Process

1. **List all docs** in `docs/` and assign a reviewer for each.
2. **Apply this checklist** to every document.
3. **Record results** in a simple table (doc name, score, top gaps, owner, due date).
4. **Create tickets** for documents scoring below 80%.
5. **Update the decision log** if any structural changes to the doc set are made (see [Decision Log](./octoacme-decision-log.md)).
6. **Re-score** after fixes are merged to confirm improvement.

---

## Related Documents
- [OctoAcme Project Management Overview](./octoacme-project-management-overview.md)
- [OctoAcme Personas](./octoacme-roles-and-personas.md)
- [OctoAcme — Decision Log](./octoacme-decision-log.md)
- [docs README](./README.md)
