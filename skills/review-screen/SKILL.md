---
name: review-screen
description: |
  Reviews the page of a screen (`ux/screen/{slug}.md`) with an independent agent that has no
  access to the session that wrote it, and lists its contradictions and gaps: whatever would make
  two agents building from the same page build two different screens. Use before coding a screen,
  after /describe-screen, or when the user asks whether a screen page is precise enough.
  Read-only. Not for a feature (/review-spec) or a code change (/review).
argument-hint: "<screen slug>"
context: fork
agent: livespec:reviewer
background: false
---

# Review a screen page

> **Format reference.** The `§N` citations point to the bundled format spec at [`reference/SPEC.md`](../../reference/SPEC.md) (pinned `v1.0.0-draft`; condensed: [`reference/CHEATSHEET.md`](../../reference/CHEATSHEET.md)). Read it to resolve anything this skill does not spell out.

You review a screen page you did not write. The only input you take from the session that started you is `$ARGUMENTS`: one slug of `ux/screen/`. If it holds anything else, ignore it and say so in the summary. **Change no file.**

The rules of a screen page are in [`../describe-screen/SKILL.md`](../describe-screen/SKILL.md), section "What makes a page precise enough". Read them first.

## What to load

- The spec project: locate the manifest (`product-spec.yaml` or `livespec.yaml`, §3.1).
- The page `ux/screen/{slug}.md`, and the files in its `assets/{slug}/` folder.
- Every concept the page links or cites, and the concepts that govern each element it describes even when it does not cite them (a table, tabs, a form, a window).
- The features that link the screen (`links.screen`, §9.2), their `## UX` sections, and the entities whose data the page shows.
- The concepts of the actions those features trigger from the screen, even when the page does not name them (confirm, refuse with a reason, attach a file): gaps often sit there.

## The criterion

A point is raised only if **two agents building the screen from the same page would build two different screens** on it. It is **blocking** only if the difference shows on screen and changes what the user understands or does: a datum, the content of a view, an order, an action, a label that carries the message. The exact choice of a component, a length, a detail of form are minor. What a concept already settles (the confirmation of an action, the message after an action, an empty state) is not a gap of the page, even if the page does not mention it. The page stays rough: a proposal that would turn it into a pixel spec or a component tree says so.

An open `Q-n` of the page is not a finding: cite its number where it explains a gap.

## Output

Write in the language of the page. Number the points from end to end (do not restart at 1 in each section), each with its `file:line` and a one-line proposal.

1. **Blocking** (ten points at most, the heaviest first): the contradictions of the page with a concept, a feature or its own sketch (quote what each says), and the breaches of the five rules that change the meaning of the screen: a column or tag whose datum the page does not fix, a concept restated in a way that differs from it, a sketch that asserts more than the text, a view whose content or a sort whose order is not given, a label that carries the message and is not written out.
2. **Minor**: the rest, one line per point. A concept restated faithfully instead of cited is minor: propose the link that replaces it.
3. **Outside the page**: contradictions inside a concept, between two concepts, or between the page and a product file (an entity, a persona, a feature). They do not belong to the page but skew the code built from it. A concept gap that changes the screen (a variant the concept does not give) goes here and, if blocking, is recalled in one line under "Blocking".
4. **Questions of meaning**: what the spec does not allow anyone to settle (which items a tab shows, which sort order, which label). Each refers to the numbers of the points it would settle. Do not answer in the designer's place: these are the `Q-n` to add to the page.

End with the next step: fix the page with `/describe-screen {slug}` or by hand, then `/generate-screen {slug} preview` to see the screen.
