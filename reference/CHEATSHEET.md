# LiveSpec Cheatsheet

Condensed reference for humans and agents. The normative source is `SPEC.md`.

---

## Project structure

```
my-project/
├── product-spec.yaml      # Manifest (required; or livespec.yaml)
├── product/{type}/{slug}.md
├── ux/{type}/{slug}.md
├── tech/{type}/{slug}.md
└── features/[{area}/]{slug}.md
```

An entity's assets sit in `assets/{slug}/` next to its file (`ux/screen/assets/{slug}/`, `features/[{area}/]assets/{slug}/`) and are referenced from the body: `![What it shows](assets/{slug}/file.svg)`. `assets` is never an area.

The four top-level folders are **fixed and exhaustive**. Extensions go through sub-types, never new top-level folders.

## Manifest

One per project root, named `product-spec.yaml` or `livespec.yaml` (equivalent, never both).

```yaml
format_version: "1.0"
name: My Project
description: optional
mode: loose      # or strict
```

## Concept types (core taxonomy)

| Location    | Type slug              | Purpose                                                    |
|-------------|------------------------|------------------------------------------------------------|
| `product/`  | `persona`              | User archetype.                                            |
| `product/`  | `pain_point`           | User or business pain the product addresses.               |
| `product/`  | `goal`                 | Outcome a persona seeks (not an organization objective).   |
| `product/`  | `principle`            | Guiding belief.                                            |
| `product/`  | `constraint`           | Standing limit or quantitative rule (incl. regulatory).    |
| `product/`  | `entity`               | Durable domain object (User, Order, Invoice…).             |
| `product/`  | `glossary_term`        | Term used consistently across specs.                       |
| `ux/`       | `ui_component`         | UI component with usage rules.                             |
| `ux/`       | `design_principle`     | Guiding belief for UX decisions.                           |
| `ux/`       | `ux_pattern`           | Reusable interaction or layout pattern.                    |
| `ux/`       | `screen`               | Durable interface surface (route, regions, states).        |
| `tech/`     | `coding_standard`      | Coding rule or convention.                                 |
| `tech/`     | `architecture_decision`| Architectural choice and rationale.                        |
| `tech/`     | `external_system`      | System the product integrates with but does not build.     |

Recommended extension namespaces: `{concern}_convention` (e.g. `api_convention`), `{concern}_pattern` for UX.

## Concept file anatomy

```markdown
---
tags: [optional]
links:
  {other-type-slug}: [slug-1, slug-2]
---

# Title

Single-paragraph summary (required).

## Author-defined section (optional)
Free-form markdown.

## Questions (optional, the one reserved name)
- [ ] Q-1: ...
```

Frontmatter is optional. Omit entirely if empty. A concept holds no spec item other than `Q`, and only in `## Questions`: same syntax and ID rules as in a feature (§6.4).

## Feature file anatomy

```markdown
---
links:
  persona: [solo-user]
  pain_point: [forgetting-tasks]
  goal: [stay-organized]
  entity: [todo, list]
  constraint: [max-list-size]
  external_system: [stripe]
  feature:
    requires: [auth-sign-in]
    triggers: [send-reminder]
    extends: [export-csv]
assets:                    # optional metadata; the body reference suffices
  - id: 019c5325-d453-760e-a970-396b261743b2
    type: wireframe        # or mockup, diagram, screenshot, reference
    title: Sign-in flow
    description: Optional
    path: assets/sign-in/wireframe.svg
---

# Feature Title

Opening paragraph (required). Common idioms:
- User-facing: "As a {role}, I want {capability} so that {value}."
- Subsystem: "When {trigger}, the system {action} so that {outcome}."

## Requirements
- [ ] REQ-1: ...
  - [ ] AC-1.1: ...
## Assumptions
- [ ] AS-1: ...
## Questions
- [ ] Q-1: ...
## Limitations
- [ ] LIM-1: ...
## UX
- [ ] UX-1: ...        (plus free-form notes)
## Tech
- [ ] TECH-1: ...      (plus free-form notes)
```

In **loose mode** (default), section names and order are flexible. In **strict mode**, only the canonical sections above are allowed, in the listed order.

## Spec items

| Type  | Where                       | Form                                       |
|-------|-----------------------------|--------------------------------------------|
| `REQ` | top-level in `## Requirements` | `- [ ] REQ-1: body`                      |
| `AC`  | nested under its REQ (2 sp)  | `  - [ ] AC-1.1: body`                    |
| `AS`  | top-level in `## Assumptions`| `- [ ] AS-1: body`                        |
| `Q`   | top-level in `## Questions` (feature or concept) | `- [ ] Q-1: body`        |
| `LIM` | top-level in `## Limitations`| `- [ ] LIM-1: body`                        |
| `UX`  | top-level in `## UX`         | `- [ ] UX-1: body`                         |
| `TECH`| top-level in `## Tech`       | `- [ ] TECH-1: body`                       |

Checkbox states: `[ ]` open, `[x]` done, `[-]` cancelled. AC nesting is **exactly one level**; deeper is invalid. Only REQs have children.

**Requirement or direction?** `REQ` / `AC` say *what* the feature does; `UX` / `TECH` say *how* this feature is built to do it. Test: could another implementation satisfy every REQ and AC while contradicting the statement? Yes: direction. No: AC. A direction that applies beyond the feature is a concept (`ux_pattern`, `coding_standard`, `architecture_decision`), linked from the feature. A changed direction is a new item; the old one goes `[-]` with `→ Superseded by [TECH-3]: ...`.

**Requirement or acceptance criterion?** A `REQ` states one need or rule; an `AC` states one case in which it is checked (a condition and its outcome, with values). Test: is the statement a case of its parent's sentence? Yes: AC. It has its own trigger, actor or outcome: REQ. One fact per AC; no value in the REQ that its ACs give; no rationale or mechanism in either. A behavior is stated once, in the feature that owns it, and referenced elsewhere. Exact wording shown to users is a `UX` item; the `AC` says what the user learns.

**IDs are file-scoped and immutable.** Never reuse or renumber. An AC's prefix is its parent REQ's number (`AC-3.1` under `REQ-3`).

Inline references: `[REQ-3]` (same file), `[feature-slug#REQ-3]` (cross-feature).

Resolution note (closed items only): start a continuation line with `→ `, one per item maximum.

```markdown
- [x] Q-1: Should we paginate?
  → Yes, paginate by 50 with an opaque cursor. Decided 2026-03-12.
```

## Linking

- All structured links live in `links:` frontmatter, keyed by target type slug (always singular).
- Slug rule: `^[a-z0-9]+(-[a-z0-9]+)*$` (kebab-case ASCII). Type slugs are snake_case (`pain_point`).
- **Concepts may link to concepts** (e.g. `persona` → `pain_point`, `goal` → `persona`, `entity` → `entity`) just like features link to concepts. Same `links:` field, same resolution.
- **`feature:` is the only typed-relation key**: accepts either an untyped list **or** a typed object (`requires` / `triggers` / `extends`); pick one form per key. Typed relations apply only between features.
- **Concept↔feature relations are carried by the concept type**: no need to type them. `constraint: [...]` already means *respects*, `entity: [...]` already means *manipulates*, `external_system: [...]` already means *integrates with*.

## In-prose references

Inside any concept or feature body, reference other entities with a relative Markdown link to their file (recommended, clickable in any forge or editor), or with a wiki-style syntax:

| Form                       | Use when                                                                    |
|----------------------------|-----------------------------------------------------------------------------|
| `[text](relative/path.md)` | Recommended. Text is free; the path, relative to the current file, decides. |
| `[[type:slug]]`            | Wiki-style, explicitly typed.                                               |
| `[[slug]]`                 | Wiki-style shorthand. Only when `slug` is unambiguous.                      |

Examples: `the [solo organizer](../persona/solo-organizer.md)`, `see [Remind on due date](../../features/notifications/remind-on-due-date.md)`, `[[persona:solo-organizer]]`, `[[remind-on-due-date]]`.

Write the link text so it reads naturally in the sentence: the target's title, or the term as the sentence uses it (`the [todos](../entity/todo.md)`). For wiki-style references, the type prefix is `feature` for features and the concept's type slug for concepts. Pick one form per project.

Frontmatter never carries either form: `links:` keeps plain slugs under type keys.

**In-prose vs frontmatter** have different purposes:
- `links:` frontmatter = structural relations (indexed, audited, presented in graphs)
- references in prose = reading aids (contextual mentions, not exhaustive)

A reference may appear in prose without `links:`, and vice-versa. When a relation is *structurally meaningful*, declare it in `links:` regardless of whether you mention it in prose.

## Spec ↔ code linking

In any source file, in a host-language comment, with the verb that fits the item:

```js
// implements: full-text-search#REQ-3      (REQ, AC, UX, TECH: this code realizes it)
```

```python
# see-spec: full-text-search#AS-1          (AS, Q, LIM: this code depends on it)
```

```html
<!-- implements: idempotency#REQ-1 -->
```

Both verbs are accepted on every item type, so a marker with the less fitting verb still resolves; only `implements` counts toward coverage. The legacy `livespec:` verb is still read (as `implements:`) but never written.

One marker MAY list several items of the **same** feature, comma-separated, no whitespace in the payload:

```js
// implements: analyze-current-page#REQ-1,REQ-2,AC-3.2
```

Marker = verb + `:` + space(s) + `{feature-slug}#{spec-item-id}`, optionally followed by `,{spec-item-id}` for more items of that feature. Feature slugs are globally unique within `features/`, so the area is not in the marker: markers survive feature moves. Reference items in different features with one marker each.

## Anti-patterns

### Don't put work in the spec
- **No** features for migrations, upgrades, refactors: those are tasks. Document the *target state* as a REQ in an existing feature or a `tech/` concept.
- **No** `status` field, assignees, due dates, kanban states. Progress lives in checkbox states (`[ ]` → `[x]`) and external trackers.
- **No** "ephemeral implementation context" in `## Tech` ("I'm here, next step is X"). That belongs in PR descriptions or task trackers.
- **No** bug tracking. `LIM` records a known limitation the software has today, accepted for now (`LIM-1: Two collaborators marking the same todo done within seconds produce two completion events`). A defect scheduled for a fix goes in the tracker. A case a reader would expect to be handled and that is not is a `LIM` too. When specifying existing software, observed but unintended behavior is a `LIM`, never a `REQ`. Never phrase a `LIM` as a task.
- **No** tasks as directions: `TECH-1: Search uses tsvector`, not `TECH-1: Add a tsvector index`.

### Don't confuse types
- A document is **either** a feature **or** a concept, never both. `features/auth/two-factor.md` (ships) and `tech/security_convention/two-factor.md` (standing convention) may coexist; one file MUST NOT try to be both.
- If a "concept" you're writing has acceptance criteria, it is a feature: move it.
- If a feature states a rule that clearly applies elsewhere, extract it as a concept first, then link from the feature.

### Don't over-fragment
- Prefer **REQ first, extract to feature later** when in doubt about granularity.
- Prefer **start coarser, split later** for features: easier than consolidating fragmented features.
- AC nesting beyond one level is invalid. Multiple REQs are the answer.

### Don't invent format
- No block-level constructs inside spec item bodies (headings, fenced code blocks, tables). Move them to `## Tech` / `## UX` prose, or split them into `UX` / `TECH` items, and reference by ID.
- No new top-level folders. Extension types go inside the existing four.
- In-prose references resolve only to whole entities (concept/feature file). To reference a spec item, use `[REQ-3]` (same file) or `[feature-slug#REQ-3]` (cross-feature).

### Don't break references
- Slugs SHOULD be stable. Renaming a file breaks inbound links.
- Moving a file (e.g. a feature to another area) breaks the relative Markdown links to it and from it: rewrite them in the same change.
- Spec item IDs are immutable. To remove an item without breaking inbound refs, mark `[-]` (cancelled), don't delete.
- Gaps in IDs (`REQ-1, REQ-3, REQ-7`) are valid. Don't renumber to close gaps.

---

When in doubt, the canonical reference is `SPEC.md`. The `examples/todo-app/` directory shows a complete project applying all of the above.
