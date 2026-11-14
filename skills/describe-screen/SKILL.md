---
name: describe-screen
description: |
  Writes or completes the page of a screen (`ux/screen/{slug}.md`) from any visual or descriptive
  input: a design-tool link or export, a screenshot, a sketch, a whiteboard photo, a screen of
  another application taken as a model, notes, a few lines of text. Translates the input into the
  project's ux/ concepts and turns every departure or gap into an open question. The page is what
  the code of the screen follows, and the input of /generate-screen. Use when a mockup arrives, to
  describe a new screen, or to rewrite a screen page ("describe the settings screen", "here is
  the mockup of the dashboard"). To check a page without changing it: /review-screen. Not for the
  `## UX` section of a feature (/frame-ux).
argument-hint: "<screen slug or name> [input]"
---

# Describe a screen

> **Format reference.** The `§N` citations point to the bundled format spec at [`reference/SPEC.md`](../../reference/SPEC.md) (pinned `v1.0.0-draft`; condensed: [`reference/CHEATSHEET.md`](../../reference/CHEATSHEET.md)). Read it to resolve anything this skill does not spell out.

A `screen` is a `ux/` concept: a durable surface of the interface that many features modify over time (§6.2). Its page says what the surface is for, how it is reached, its zones, the data it shows and its states. The code of the screen follows the page, never the mockup it was written from: a rule that only the mockup shows does not reach the code.

Argument: the screen (a slug of `ux/screen/`, or the name of a new screen). The input comes with the request and can be anything visual or descriptive; several inputs can be combined (a screenshot and the designer's annotations).

## Guardrails

- **No real confidential data.** An input that shows real personal or confidential data (a screenshot of the application in production with real customers, real records, real names) is not used, and nothing is copied from it: stop and ask for the same screen with fictitious data, or for a description. Mockups, screens with fictitious data and screens of unrelated applications are fine.
- **The page describes the target.** A screen of an existing application is a model: keep what the input shows on purpose and leave out what it shows by accident (its look, its bugs). The look comes from the `ux/` concepts.
- **The designer decides.** You put the input into the spec; you do not fill its gaps with your own choices. A gap is a `Q-n`, never a default.
- **A design-tool link** (a Figma frame, for instance) is read only through a tool this session already has for it. Otherwise ask for an export or a screenshot of the frame, with its annotations. Never scrape the tool's website.

## What makes a page precise enough

The test of a screen page: **would two agents building the screen from this page, and the concepts it cites, build two different screens?** Write so that the answer is no on everything the user sees or does. These rules follow from it:

1. **The datum before the form.** Each column, field or tag says first which datum it shows, tied to its entity (`product/entity/`), then its form.
2. **A concept is cited, never restated.** An element a `ux/` concept governs cites it with a relative link, without rephrasing its rule: an approximate restatement ends up contradicting it. Only an exception is described, and it names the concept it departs from.
3. **A layout sketch shows the zones and their order, nothing more.** It does not place a button and asserts nothing the text or a concept contradicts. A state that changes the layout (a panel open) gets its own sketch.
4. **Each view says what it holds; each sort gives its order.** A tab or a filter says which items it keeps. A default sort over values of different kinds gives the order of each.
5. **The labels that carry the message are written out in full**, in quotes.

A screen page holds no acceptance criteria and lists no features (§6.5): the behavior that ships (who may do what, the effect of an action, the cases) stays in the features, which link the screen with `links.screen` (§9.2). The page stays rough: it gives the meaning of the screen (which data, which elements, in which order, with which labels), and leaves sizes, colors and components to the concepts. No pixel value, no color.

## Steps

1. **Locate the project** (`product-spec.yaml` or `livespec.yaml`, §3.1) and read its `mode`. Never assume a path.
2. **The features.** Find those that link the screen (`Grep` for `screen:` lists naming the slug under `features/`), or by subject. Read them in full, with their `## UX` sections, then the entities and other concepts they link. A screen can exist before its features: its data then comes from the input and from the entities.
3. **The existing page.** If `ux/screen/{slug}.md` exists, read it. Then decide from the input:
   - **part of the screen** (a panel, a window, a tab, a state): complete the page without touching the rest, and review the statements the added part makes obsolete;
   - **the whole screen**: rewrite the page from the input. The previous version stays in git.

   When in doubt, complete, and say so.
4. **Translate the input into concepts.** For each element of the input (a list, tabs, a panel, a button, a tag, a field), find the `ux/` concept that governs it (`ui_component`, `ux_pattern`, `layout`, `design_token`, `content_pattern`, `form_pattern`, `navigation_pattern` or the project's own types, §6.2) and read it. Three cases:
   - the concept exists and the input follows it: the page cites it with a link, without restating it;
   - the input departs from it: write the departure as an exception that names the concept, and add a `Q-n` asking whether it is a choice of this screen or a change of the concept for every screen. Do not edit the concept;
   - no concept covers it: describe the element as plainly as possible in the page and add a `Q-n` asking whether it becomes a concept. Do not write the concept.
5. **Write the page** `ux/screen/{slug}.md`. A concept body is free-form (§6.4): follow the sections the sibling screen pages already use. Where there are none yet, cover the purpose of the screen and who uses it, how it is reached, its zones (a text sketch, then one bullet per zone), its states when they depart from what the concepts say, and its questions. Then:
   - `links:` to the concepts the screen uses and the entities it shows (§9.2), plain slugs; in-prose references are relative Markdown links (`the [table](../ui_component/table.md)`, §9.5);
   - the labels that carry the message come from the input;
   - the title is the name of the screen's navigation entry. If the navigation is not settled, use the name the input gives and say so;
   - a link to the reference mockup in a design tool is an ordinary Markdown link (§11.2). A mockup file you store goes in `ux/screen/assets/{slug}/`, referenced from the body with alt text that says what it shows (§11.1, §11.2); it illustrates the text and shows no rule the text does not state;
   - every point the input leaves open, and every departure from a concept, is a `- [ ] Q-n:` item under `## Questions`, numbered after the highest existing one, never renumbered (§8.3).
6. **Link.** Propose `screen: [{slug}]` in the `links:` of each feature that acts on the screen. Do not rewrite their `## UX` sections: if one restates the zones the page now holds, propose that it keep the journey and what the feature adds, with a link to the page.
7. **Check the page yourself** against the test and the five rules above, and fix what belongs to the page. Then run `../../scripts/check_spec.py --json` (resolve it from this file's location; `Glob` for `**/scripts/check_spec.py` if needed) and fix the findings in the files you wrote.

Edits to `ux/` are product decisions: show the page and the proposed link changes, and let the user confirm through the diff before writing. Preserve unknown frontmatter keys, unrecognized sections and existing IDs when editing a page (§14).

## Chained from /generate-screen

When `/generate-screen` follows these steps (its step 0), do not stop to ask: what the input leaves open goes into the page as `Q-n`, then generation goes on. The end below is replaced by that of `/generate-screen`.

## End

Give the user:

- the path of the page, and whether it was created, completed or rewritten;
- the features that link the screen, or that none does yet;
- the exceptions written and the `Q-n` added, for the designer to settle, starting with those that change what the user sees or does;
- the next step: `/review-screen {slug}` for an independent read, `/generate-screen {slug} preview` to see the screen, or `/frame-ux` on the feature that will ship it.
