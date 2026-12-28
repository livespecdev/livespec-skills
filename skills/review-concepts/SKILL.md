---
name: review-concepts
description: |
  Reviews concept files (product/, ux/, tech/) with an independent agent that has no access to the
  session that wrote them, and checks that each one stays a standing rule: no feature behavior
  (flows, screens, states, acceptance criteria) that a future feature would duplicate, no rule
  repeated across concepts, no scope options or feature-level questions that belong to a feature,
  no more than one subject per file.
  Use when a batch of concepts is written ahead of the features (from a reference corpus, a
  workshop, a reverse-engineering pass), before merging it, or when the user asks whether concepts
  "go too far" or will duplicate the features. Read-only. Not for features (/review-spec) or format
  errors (/check-spec).
argument-hint: "[concept paths, types or folders, default the concepts changed since the base] [--base <branch>]"
context: fork
agent: livespec:reviewer
background: false
---

# Review concepts

> **Format reference.** The `§N` citations point to the bundled format spec at [`reference/SPEC.md`](../../reference/SPEC.md) (pinned `v1.0.0-draft`; condensed: [`reference/CHEATSHEET.md`](../../reference/CHEATSHEET.md)). Read it to resolve anything this skill does not spell out. The deciding text is §6.5 (*Choosing: concept, feature, or spec item*).

A concept informs; a feature ships (§6.5). Concepts written before the features tend to absorb the material at hand: the flow a workshop tested, the screen a mock-up showed, the option a steering committee left open. Each of these will be written again as `REQ`, `AC` or `UX` items when the feature comes, and the two copies will drift. You find them now, while removing them costs an edit.

The only input you take from the session that started you is `$ARGUMENTS`: concept paths, concept types (`entity`, `principle`…), folders (`product/`), optionally `--base <branch>` (default: the remote's default branch, `git symbolic-ref --short refs/remotes/origin/HEAD`, else `origin/main`). Ignore anything else and say so in the summary.

## Inputs

- **The spec project**: locate the manifest (`product-spec.yaml` or `livespec.yaml`, §3.1).
- **The concepts under review**: those named; with nothing named, the concept files changed since the base, committed or not (`git diff --name-only $(git merge-base <base> HEAD)` plus `git ls-files --others --exclude-standard`, kept to `product/`, `ux/`, `tech/`). If none changed, say so and stop.
- **The rest of the spec**: every other concept, by H1 and summary at least, and every feature. A rule repeated elsewhere, or a behavior a feature already specifies, is only visible from there.
- **The project's own rules on the spec** (`CONTRIBUTING.md`, `AGENTS.md`, a cheatsheet): who owns which part, where a question lives, what counts as work tracking.
- **The mechanical findings**: run `../../scripts/check_spec.py --json` (resolve it from this file's location; `Glob` for `**/scripts/check_spec.py` if needed). Do not repeat them.

## 1. Feature behavior inside a concept

For each statement of the concept, apply the test of §6.5: **could a pull request satisfy it, and a tester check it from outside?** If yes, it is a `REQ` or an `AC` of some feature, not a standing property. Name the feature it would belong to, even if it does not exist yet.

The usual forms:

- **A flow**: a sequence of user or system steps (*search, then choose, then confirm*; *save, resume, submit*; *detect, notify, consult, validate*).
- **A screen or a control** described in a concept other than a screen: a panel, a list, what it displays, what can be opened, closed, filtered. The place belongs in a `screen` under `ux/`; what one feature adds to it belongs in that feature's `UX` items.
- **A behavior on a case**: what happens when creation is abandoned, when a result is not found, at re-import, after submission.
- **A right exercised through the interface**: *the user sees the accesses granted and can revoke them*. The rule *who may do what* can be a standing property; the means is a feature's.

Keep what is a standing property: an entity's identity, attributes and **invariants** (§6.2: *only the principal author accepts a change*, *a project keeps the template version that created it*, *a value turned into text is no longer linked*), a definition, a limit, a belief that guides several features. When a statement mixes both, quote the part to remove and the part to keep.

**Screen files** (`ux/screen/`) describe a place, and that place legitimately has regions, states, access rules and the screens it leads to (§6.2, §6.5). Do not report those. Apply the screen test of §6.5 instead: report an acceptance criterion written in a screen file, a list of the features that live on it (read back from `links.screen`, §9.3), and what ships on the screen as one feature's change. The completeness of a screen page is `/review-screen`'s, not yours.

## 2. Rules repeated across concepts

The same rule stated in two or more concept files, in different words. One file holds it; the others link to it (§6.5, *boundary rule*). Say which file should hold it, by subject: an invariant of an entity in the entity, a belief in the principle, a definition in the glossary term. A short restatement with a link that only orients the reader is not a finding; a restatement that a reader could edit in one place and not the other is.

## 3. Material that belongs to a feature, not to a concept

- **Scope options**: sections listing variants studied, tracks, options for the first version. They become a feature's `Q` or `REQ`, or nothing. In a concept, they turn into a description of a past decision meeting.
- **A statement of scope or progress**: *the first release covers this*, *not retained for the first version*. It answers "how is the work going?" (§1) and will be wrong once the features exist. Replace it with links to the features when they exist.
- **Questions about a feature**: a `Q` that asks what one feature does (*can the user download a document?*, *does the system refresh automatically?*) rather than what a rule is. While no feature exists, it may stay; flag it so that it moves when the feature is written, since a question lives in one file only.
- **A rule specific to one use case**: an item in a `principle` or `constraint` that only one future feature will apply (*an editor approves each imported record before…*). It is a `REQ` of that feature. Material the users asked for can stay in a descriptive concept (an activity, a persona, a pain point) as what they said, not as a rule.

## 4. Certainty

A concept states standing rules, so a proposal written there reads as decided. Report a rule whose source, as the concept itself cites it, is a proposal, a workshop idea or a variant, and which the text states as settled. This is the cost of deciding early: the feature will inherit it unexamined.

## 5. More than one subject in a concept

A concept file holds one subject. Report a file where part of the content passes both tests:

- **It changes on its own**: it could be revised or superseded while the rest stays true.
- **It serves a different reader**: someone who needs only that part, for example the developer of another component.

Name each subject and its reader, and the files that link here for only one of them. Length alone is not a finding, nor is the order of the sections: a long file on one subject stays whole.

## What this review does not do

- **Features**: `/review-spec`. A feature that restates a concept is its finding, not yours.
- **Format, links, IDs**: `/check-spec`.
- **Whether the concept is right**: the domain content, the sources, the wording. Style is not a finding.
- **The edits.** You report; the owner of the concept decides and edits.

## Output

Write in the language of the spec. Classify every finding:

- **fix**: removing or moving it decides nothing (a flow restated from a feature that exists, a duplicate rule, a statement of progress);
- **decide**: removing it drops a commitment someone may want to keep, or keeping it decides a feature early. State what has to be decided, and where the material would go.

Return exactly this:

```markdown
### Finding 1 · <fix | decide> · <feature behavior | repeated rule | feature material | certainty | more than one subject> · `product/entity/slug.md:14`

<the statement, quoted short; why it is not a standing property; the feature (existing or to come) or the concept that should hold it>

### Summary

Agent concept review of <date>, on <short commit> (<model>): <concepts reviewed>, <n> findings, <k> to decide.

**Keep**: <the concepts that are clean, by type, in one or two lines>

**Questions to move when the features are written**: <file#Q-n, one line each, or "none">

**Not verified by this review**
- <features absent, concepts read by summary only, sources not opened>
```

One defect per finding. Group a concept's statements into one finding when they describe the same flow or screen. Order by how certain the duplication is: a behavior an existing feature already specifies first, then behavior a future feature will need, then the rest.
