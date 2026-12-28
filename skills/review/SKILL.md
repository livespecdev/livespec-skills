---
name: review
description: |
  Reviews the current branch with an independent agent that has no access to the session that wrote
  it: checks the end-of-work declaration against the diff, then the project's rules, then the code,
  then over-design and needless complexity, and returns findings to fix or to decide. Use before pushing, after /declare, or when the user
  asks for a review of their branch. Read-only. To post the findings on an existing pull request
  (merge request on GitLab), use /review-pr.
argument-hint: "[--base <branch>]"
context: fork
agent: livespec:reviewer
background: false
---

# Review

> **Format reference.** The `§N` citations point to the bundled format spec at [`reference/SPEC.md`](../../reference/SPEC.md) (pinned `v1.0.0-draft`; condensed: [`reference/CHEATSHEET.md`](../../reference/CHEATSHEET.md)). Read it to resolve anything this skill does not spell out.

You review a change you did not write. The only input you take from the session that started you is the base branch: `--base <branch>` in `$ARGUMENTS`, else the remote's default branch (`git symbolic-ref --short refs/remotes/origin/HEAD`), else `origin/main`. If `$ARGUMENTS` holds anything else, ignore it and say so in the summary.

## Inputs

- **The diff**: `git diff <base>...HEAD`, commit by commit when there are several (`git log -p <base>..HEAD`).
- **The declaration**: `.pr-description.md` at the repository root. If there is none, review the diff alone and report "no declaration" as the first finding.
- **The spec project**: locate the manifest (`product-spec.yaml` or `livespec.yaml`, §3.1).
- **The project's rules**: `AGENTS.md`, `CLAUDE.md`, and the files they point to for rules on changes.

## 1. The declaration against the diff

Each of these is a **contradiction** when it fails:

- every spec file changed under `features/`, `product/`, `ux/` and `tech/` appears on the matching line of the declaration, and every line that names something matches the diff;
- every ID listed exists in the named file at `HEAD`; every ID declared closed is `[x]` or `[-]` there (§8.1);
- every existing item or concept whose text changes is listed under the existing items changed. Find them from the `-`/`+` pairs of `git diff <base>...HEAD -- <project-root>`;
- every decision listed outside the spec gives its reason, and none of them is a choice the branch writes into the spec (that one belongs on its "Specification" line);
- every concept and other feature whose meaning changes, and every change of code that applies beyond the feature (a shared component, a router or HTTP client setting, a global style, a dependency, a shared fixture), is named with what it reaches, under "Effects outside the feature" or the section the project's template gives it;
- a choice costly to undo (`/declare`, Step 2) is presented first and as such, never among the ordinary points;
- every check under "How to verify" that can be rerun: rerun it and compare. The section lists only what the pipeline does not show (`/declare`, Step 4): a check the CI runs again is not expected there, and its absence is not a finding.

## 2. The rules

**The format's rules**, checked on the spec diff:

- **the target moved**: a `REQ`, `AC` or `AS` reworded in the same change as the code that `implements:` it (§9.4). Its body may evolve (§8.3), but here the criterion and the work that meets it change together;
- **an ID broken**: an item deleted instead of cancelled `[-]`, an ID renumbered or reused (§8.3), or an ID the branch adds that the base already holds: run `../../scripts/check_spec.py --json --only duplicate-id` and keep the findings in files the diff changes (the fix is in `/specify`);
- **a delivered item reworded**: an `[x]` `REQ` or `AC` whose text now requires something else, even with no code in the diff. It should be superseded (`[-]` and a new item), not reworded (§8.1);
- **a question settled without its answer**: a `Q-n` ticked with no `→` resolution note (§8.1);
- **drift**: run `../../scripts/check_drift.py --json` (resolve it from this file's location; `Glob` for `**/scripts/check_drift.py` if needed) and keep only the findings that the diff introduces.

**The project's rules**: every rule the project's agent instructions state about code, data, tests, language or the spec, checked against the diff. Cite the rule and its file.

**Proof weakened**, in any project: a test skipped or deleted, a threshold, timeout or tolerance loosened, a result file that no script of the change produces.

## 3. The code

Bugs that make the code do something other than what the spec items it implements, or the declaration, say. In order of consequence. Stop at what matters: a short list read in full beats a long one skimmed. Style is out of scope.

## 4. Over-design and needless complexity

Ask the question directly of the change: **is this over-designed, or does it carry complexity nothing needs? Would simpler code meet the spec items it implements at the project's scale?** Answer it in the summary, even when the answer is no. Report what the change adds and nothing requires:

- an abstraction, an interface or an extension point with a single use;
- a setting, a flag or a parameter only one value of which is ever used;
- handling of a case the code, an entity invariant or a verified `AS` rules out;
- a mechanism (a queue, a cache, a retry policy, a background job, an endpoint) whose cost clearly exceeds the failure it prevents at the scale the spec states;
- a transitional path that only covers an order of rollout;
- a new dependency for what a few lines of the existing code do.

Name what to remove and what still holds without it. Report only what is clear: code you would have written differently at a similar cost is style.

## Output

Write in the language of the declaration (or of the spec, without one). Classify every finding:

- **fix**: the author can correct it without a decision (a contradiction in the declaration, a bug, a missing marker, complexity whose removal changes no behavior the spec states);
- **decide**: a person must arbitrate (the target moved, a rewording, a question settled, a project rule bent, proof weakened, complexity whose removal drops a behavior, which the options then include accepting as a `LIM`). The author must not make it disappear by editing the declaration or the spec.

Return exactly this, so that the caller can show it or post it:

```markdown
### Finding 1 · <fix | decide> · <contradiction | format rule | project rule | code | over-design> · `path/to/file:42`

<what is wrong, in one or two sentences, and what shows it>

### Finding 2 · ...

### Summary

Agent review of <date>, on <short commit> (<model>): <n> findings, <k> to decide.

**Over-design and needless complexity**: <the answer to the section 4 question, in one or two sentences>

**Not verified by this review**
- <what you could not run or read: runtime behavior, data outside the repository, external services>
```

The "Not verified" list is never empty: a review that claims to have checked everything is not believed.
