---
name: generate-screen
description: |
  Generates a screen from its page (`ux/screen/{slug}.md`) and the project's ux/ concepts, either
  as a static preview to discuss with the designer and product, or as code that follows the
  project's tech/ conventions for a feature ready to build; then iterates by changing the spec,
  never the render. If the screen has no page yet, or a mockup, sketch or description comes with
  the request, writes the page first (as /describe-screen) and goes on. Use when asked to
  generate, mock up or code a screen ("generate the settings screen as a preview"), or to change
  a generated screen ("put the status column first"). /implement follows its code mode for the
  interface of a feature that links a screen.
argument-hint: "<screen slug or input> [preview|code]"
---

# Generate a screen

> **Format reference.** The `§N` citations point to the bundled format spec at [`reference/SPEC.md`](../../reference/SPEC.md) (pinned `v1.0.0-draft`; condensed: [`reference/CHEATSHEET.md`](../../reference/CHEATSHEET.md)). Read it to resolve anything this skill does not spell out.

Argument: the screen, then the mode (the last word, if it is one of the two). The screen is a slug of `ux/screen/`, or any input `/describe-screen` accepts: the name of a new screen, a mockup, a sketch, a description.

- **`preview`** (default when no feature linking the screen is ready to build): one static HTML file, not versioned, to show the screen quickly and settle its page with the designer and product.
- **`code`** (default when a feature linking the screen is ready to build): the screen in the project's own front-end code, versioned, part of that feature's change.

Data in any render is fictitious and plausible, with no real name or record.

## 0. Write the page first, if it is missing

- **Known slug, no free input**: go to step 1.
- **No page for this screen**, or a free input comes with the request: follow [`../describe-screen/SKILL.md`](../describe-screen/SKILL.md) end to end, its checks included, then generate from the page written. In this chain you do not stop to ask: what the input leaves open becomes a `Q-n` of the page, and the render takes the most plausible option, listed in "Choices made" (step 7).

Only the guardrail of `/describe-screen` on real confidential data stops the chain. Nothing is generated then.

**In `code` mode, a page written in this chain is not enough to build on.** Its `Q-n` go to the designer first: generate a `preview` instead, and say so.

## 1. The need

- Locate the project (`product-spec.yaml` or `livespec.yaml`, §3.1). Read `ux/screen/{slug}.md`: access, zones, labels, exceptions, states, questions, and its assets.
- Read the features that link it (`links.screen`, §9.2) and their `## UX` sections. In `code` mode, the feature being implemented settles which part of the screen is built now: the zones that belong to other features are not built ahead of them.
- Read personas, entities and glossary terms only for plausible data (the format of a number, the values of a status, the domain's labels).

## 2. The concepts to load

The concepts the page links, then, for each element on the screen, the `ux/` concepts that govern it: the page layout, the design tokens (typography, colors, spacing), the components present (`ui_component`), the patterns of the interactions shown (`ux_pattern`, `form_pattern`, `navigation_pattern`), and the writing rules (`content_pattern`). A long token file is searched (`Grep` the value or the token you need) rather than read whole. The rest of `ux/` is not needed.

In `code` mode, read as well the `tech/` concepts that govern front-end code (`coding_standard`, `*_convention`, `architecture_decision`), the feature's `## Tech` section, which says where the data comes from, and two or three existing screens of the codebase, to follow their structure, components and naming.

## 3. The mode

- **`preview`**: values come from the design tokens. One file, inline CSS, no framework, not navigable, with a top band saying it is a non-functional preview generated from the spec. System font, simple line drawings or characters instead of an icon set, a desktop reference width unless the page says otherwise. The default state first, then each state that has its own sketch in the page, one below the other, each under a caption. Wrap each state, without its caption, in `<section data-state="<kebab-case name>" data-caption="<the caption>">`, so that `/declare` can take one image per state.
- **`code`**: the project's conventions decide: its framework, its component library, its structure, its styling rules. Build with the components and tokens the project already has; a value hard-coded where a token exists is a defect.

## 4. Apply the spec

- **Build from the spec only.** The render follows the page and the concepts, not the input the page was written from, nor the look of another application. What is missing goes into "Choices made", so that the spec gets completed.
- **Order of priority**, when they disagree:
  1. an exception the screen page states explicitly, naming the concept it departs from;
  2. the rules of a concept;
  3. the rest of the screen page (access, zones, states);
  4. the `UX` items of a feature, which must agree with the page: a disagreement is a contradiction to report.
- **What the spec does not settle**: take the option closest to the concepts, and list it. An open `Q-n` of the page is answered the same way, and listed.
- **Do not invent** a screen or a window the spec does not describe. The action that would open it is simulated by a short message, and listed.
- **The application frame** (header, navigation) belongs to the application: in `code` mode the screen does not contain it unless the project's structure says so; in `preview` mode, show it as an empty band.

## 5. Place the render

**`preview`**: write `previews/{slug}/{slug}.html` at the repository root. Check that `previews/` is git-ignored (`git check-ignore`); if it is not, propose the `.gitignore` line to the user. Give the user the full path to open in a browser.

**`code`**:

1. Place the screen where the codebase's structure puts it, following the existing screens; add its route when the screen is a page.
2. Data comes from the service or store the `## Tech` section describes. If it does not exist yet, it is part of the feature's work (`/implement`): leave no fictitious data in the codebase.
3. Place `implements:` markers (§9.4) where one code site applies a `UX` item, as `/implement` does.
4. Run the project's checks that cover the files you wrote (format, lint, type check, build, style checks), as its scripts and CI define them. Fix until they pass: a screen that does not pass is not handed over.
5. Do not start a long-running dev server yourself: tell the user how to run it.

## 6. Check the render against the page

Go through the page zone by zone and confirm each datum, label, order and state appears as written. A difference is either a fix to the render or an entry in "Choices made".

## 7. Choices made

Five headings, each with the file concerned:

- **Contradictions**: two files (or the page and its sketch) say incompatible things; quote each and what was kept, along the order of step 4;
- **Gaps**: what neither the page nor the concepts say, and what was chosen;
- **Deliberate deviations** from the concepts;
- **Simulated elements**, or elements not drawn;
- **Free choices** of no consequence.

If the page was written in step 0, one more heading first: **To settle in the spec**, with the `Q-n` added and the option the render took for each.

In `preview` mode, write them to `previews/{slug}/CHOICES.md` next to the render, nothing in the render itself. In `code` mode, write nothing in the repository: give them to the user, so that contradictions and gaps become `Q-n` of the page or of the feature, and the deviations go under "Decisions outside the spec" in the pull request description (`/declare`).

End by giving the user: the path of the render, the result of the checks (`code`), a summary of "Choices made", and, if the page was written in step 0, its path and its `Q-n`.

## 8. Iterate

The spec rules; the render is only an output of it. When the user asks for a change after a render, **do not edit the render**: change the spec, then generate again.

1. **Sort the request**:
   - **Content or layout of this screen** (a column, the order of the zones, a label, a state): change the screen page, along the rules of `/describe-screen`.
   - **A choice of this screen that departs from a concept**: an exception in the screen page that names the concept. It wins over the concept for this screen only. If the choice likely holds for other screens, say so: the concept should change instead, as its own reviewed change.
   - **A rule of a component or a pattern** ("secondary buttons as text"): do not write it in the screen. Propose the change of the concept, and say that it touches every screen.
2. Edits to `ux/` are product decisions: show the change and let the user confirm it before writing. Then run `../../scripts/check_spec.py --json` on the files you changed.
3. **Tell the user what changed in the spec**: the file and the sentence added or changed, one line per change.
4. **Generate again** in the same mode, from the changed spec, through steps 4 to 7. "Choices made" is rewritten in full, without history.
5. **When the preview suits the designer and product**, the page is ready for the feature that will ship the screen: `/frame-ux` links it, `/implement` builds it in `code` mode.
