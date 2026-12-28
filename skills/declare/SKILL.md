---
name: declare
description: |
  Writes the end-of-work declaration of the current branch: the pull request description (merge
  request on GitLab),
  stating what the change implements and changes in the spec, what was checked, what to watch and
  what is left, into `.pr-description.md`, then sets it on the request with `gh` or `glab` once
  the user confirms. Use when work on a branch is finished, before a pull
  request is opened or updated, or when the user says "open the PR", "open the MR",
  "write the declaration". /finalize offers it at the end of a feature. Not for committing (/finalize) or reviewing (/review, /review-pr).
argument-hint: "[--base <branch>]"
---

# Declare

> **Format reference.** The `§N` citations point to the bundled format spec at [`reference/SPEC.md`](../../reference/SPEC.md) (pinned `v1.0.0-draft`; condensed: [`reference/CHEATSHEET.md`](../../reference/CHEATSHEET.md)). Read it to resolve anything this skill does not spell out.

The declaration exists to make the review of the diff easier: it tells the reviewer what to read first, what to skim, and what the diff does not show. Whatever does not serve that review stays out. You state what this branch does, what you checked that the CI does not show, what you left undone and what you are unsure about. The declaration is testimony: a reviewer, person or agent, checks it against the diff (`/review`, `/review-pr`). Write it so that a false claim is easy to catch, not so that the work looks finished.

Run this skill in the session that did the work: only that session knows what it ran and what it assumed. The declaration describes one change. It never goes into the spec files (§1): it lives in the pull request description.

## Step 1: Scope

Base = `--base <branch>` in `$ARGUMENTS`, else the remote's default branch (`git symbolic-ref --short refs/remotes/origin/HEAD`), else `origin/main`. Read `git log --oneline <base>..HEAD`, `git diff --stat <base>...HEAD` and `git status --short`. If there are uncommitted changes, say so and ask whether they belong to the change before going on.

Locate the spec project (`product-spec.yaml` or `livespec.yaml`, §3.1). Never assume a path.

## Step 2: Template

Use the project's pull request template when there is one: `.gitlab/merge_request_templates/Default.md`, `.github/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE.md` or `docs/pull_request_template.md`. Otherwise use [`template.md`](template.md) next to this file. Write in the template's language. Keep every section; an empty one reads "none" (or the template's equivalent) rather than being dropped. The one exception is the existing items changed line: drop it when no existing text changes.

**Two readers.** The person who decides on the product and the person who reviews the code both read the top of the description. It says what the change lets the user do, what is costly to undo and what is uncertain, without opening a file. The IDs and the lists of spec items come after.

**Plain words, few IDs.** Outside the "Specification" section, a point says what changes for the user or for the code, in words a reader understands without opening the spec. An ID follows in parentheses only when the reader must open that item: a question to answer, a criterion left out. Describe the scope in words ("log a completion while offline"), not as a list of `REQ` and `AC`.

**Main points first.** In a section that lists choices or changes to the spec, the points that are costly to undo come first: a reading of a requirement or criterion that drives the data model, the calls to other systems or the access rules, an architecture choice no `tech/` concept covers, the address of a new page. Each one says what the code rests on, and what a different answer would force to redo. A choice that stays inside one component is an ordinary point.

**Reading order.** When the branch changes more than a few files, end the opening section with one sentence giving the files to read first, in order (the spec, then the code that carries the decision), and those that only wire things up and can be skimmed (build files, scripts, generated code).

**Leave out**:
- what the spec, a code comment or a build file already says: for a choice, keep only its reason and the option set aside;
- how you worked: the environment you built in, a workaround for your own machine, the order of your attempts;
- counts that teach the reviewer nothing, such as the number of tests that pass;
- labels the reviewer has to decode: say what was done and what happened;
- the reviews the change needs (a design review, another reviewer, the product owner): the pull request is where they happen.

## Step 3: Specification

Read `git diff <base>...HEAD -- <project-root>`. Qualify every ID with its file slug (`log-completion#AC-2.3`, §8.3), written as a relative Markdown link to the file. Fill each line:

| Line | What goes there |
|---|---|
| Existing items changed | Every existing item or concept whose text changes, whatever its checkbox. Find them from the `-`/`+` pairs of the spec diff. Bodies are mutable and git is their history (§8.3), so this line is the only place a reviewer sees them. Never leave one out: a criterion rewritten to fit the work is the first thing a reviewer looks for. One line each: the item, and what changes in its meaning. Do not quote the old and new text: the diff shows it. Purely editorial changes (a typo, a clearer phrasing with the same meaning) are grouped on one line. Drop the line when there are none. |
| Implemented by the code | The `REQ` and `AC` the code of the branch satisfies, from the `implements:` markers it adds or moves (§9.4), otherwise from the feature it works on. |
| Features changed | Items added, or whose checkbox goes to `[x]` or `[-]`, under `features/`; `UX-n` and `TECH-n` directions added or superseded. |
| Concepts changed | Files added or changed under `product/`, `ux/`, `tech/`, one line per layer. They are product decisions (§6): the reviewer reads them with the features that cite them. |
| Questions | `Q-n` ticked, with their `→` resolution note (§8.1), and those the branch brings evidence to while leaving them open. |

Then fill the section "Decisions outside the spec": every choice the feature, its `## UX`/`## Tech` sections and the concepts did not settle, such as a threshold, a library, a format or a skipped case. Give each one its reason, and the option set aside when another was considered. A choice the branch writes into the spec is not listed there: it goes on its line under "Specification". A choice belongs in the spec when it will still hold after the current sprint and applies beyond this change; the reviewer decides for the others.

**Effects outside the feature.** Then fill the section of that name: what the branch changes for screens and features the reader is not looking at. One line each, with what it changes and what it reaches:

- a concept or another feature whose meaning changes;
- a change of code that applies beyond the feature: a shared component, a router or HTTP client setting, an interceptor, the common handling of errors, a global style, a dependency added or upgraded, a fixture several tests share.

This is where the reviewer looks for regressions, so list an effect here even when another section names it. When the project's template has no such section, put these lines under "Points of attention".

## Step 4: Checks

Run the checks the CI runs on the files the branch changes, as the project defines them (`package.json` scripts, `Makefile`, CI workflow files): the spec checks when the branch changes spec files, the format, lint and tests of a module when it changes that module's code. If a check cannot run because a dependency is missing, install the project's declared dependencies instead of skipping it. Fix what fails before writing the declaration.

Do not list these checks under "How to verify": the CI runs them again, and the pipeline shows their outcome to the reviewer. The section holds only what the pipeline does not show, each with what was done and what happened:

- a check that no committed test runs again, such as removing a guard to watch the test that must catch it fail;
- a manual check, such as walking through the flow in the running application;
- a check the CI does not cover, or one you could not run, said as such.

When there is none, the section reads "none beyond the CI". A project with no CI has no pipeline to show anything: list the checks you ran, with their outcome. A check you did not run is not listed: put it under "Out of scope and follow-ups" if someone should run it.

## Step 5: Project rules

Read the project's agent instructions (`AGENTS.md`, `CLAUDE.md`) and the files they point to for rules on changes. If this session did something they forbid, stop and tell the user instead of writing the declaration.

## Step 6: Prose

Short, one point per line:

- **Points of attention**: what you assumed without evidence, what you tested on one case only, what would break first. This is the section a reviewer reads. "None" there is a claim of full confidence: give the reason, or fill it.
- **Out of scope and follow-ups**: what is deliberately not done, and any spec change the work suggests but does not make.

## Step 7: Captures

When the branch adds or changes what a screen shows, propose captures: the reviewer sees the screen without running the branch. Otherwise skip this step. Propose, do not capture unasked, unless the project's instructions ask for captures.

- **What to capture.** The screen in the locally running application, in the states the change touches (default, empty, error, an open dialog), once per role when the role changes what it shows. For a branch that only changes the spec, the preview of the screen page (`/generate-screen`), one image per element marked `data-state`. A state you cannot reach is not captured: say so.
- **How.** The project's own capture command when it has one (its agent instructions, `Makefile`, `package.json`), otherwise a browser tool the session has. If neither exists, or the application is not running and the project gives no way to start it, say what is missing and go on without captures.
- **Fictitious data only.** Capture a local environment with test data, never production. Look at each image before going on: a broken render, or a datum that could be a real person's or customer's, stops the step.
- **Where they go.** Write the images to a git-ignored folder: they are attached to the request, not committed. Reference each one in the section "Captures", with alt text that says what it shows, under a line that says which render they come from and at which commit. A preview is announced as such: the reader must not take it for the application. When the project's template has no such section, put it right after the opening section.

When the screen changes later, capture again and replace the images.

## Step 8: Write

Check that `.pr-description.md` is git-ignored (`git check-ignore`). If it is not, propose the `.gitignore` line to the user. Fill the template into `.pr-description.md`. If the file exists, rewrite it in full rather than appending: one declaration per change, edited in place.

**Do not tick a checklist** if the template has one: it records what the person who opens the request did.

The file is the working copy of the declaration even when you publish it: `/review` reads it there.

## Step 9: Publish

Show the declaration. Then detect the host from `git remote -v`: GitHub uses `gh`, GitLab uses `glab`. A self-hosted GitLab may not say so in its URL: match the remote host against `glab auth status`. If the host is still unclear, ask the user. If the CLI is missing or not authenticated, say so and go to Step 10.

Find the request opened from the current branch (`gh pr view` / `glab mr view`), then propose the one action that fits and wait for the user's answer:

| Situation | Proposal |
|---|---|
| A request exists | Replace its description: `gh pr edit <id> --body-file .pr-description.md` / `glab mr update <id> --description "$(cat .pr-description.md)"`. |
| No request, the branch is pushed and its upstream is at `HEAD` | Open it as a draft against the base branch (without its remote prefix): `gh pr create --draft --base <base> --title "<title>" --body-file .pr-description.md` / `glab mr create --draft --target-branch <base> --title "<title>" --description "$(cat .pr-description.md)"`. Propose the title (default: the subject of the only commit). If `/review` has not run on this declaration, offer it first: an open request is visible to others. |
| No request, the branch is not pushed or is behind | Publish nothing. Go to Step 10. |

**With captures**, the images are uploaded at the same time, and their visibility follows the repository's: name them in the proposal. The local paths of the description must become links to the uploaded files:

- GitHub: add `--attach <file>` for each image to `gh pr create` or `gh pr edit`. A reference to the same file in the body is rewritten to the uploaded one; paths are relative to the body file. An older `gh` has no `--attach` (`gh pr edit --help`), and some tokens are refused.
- GitLab: upload each file with `glab api --method POST "projects/:id/uploads" --form "file=@<file>"`, and put the `markdown` it returns in place of the local reference before setting the description.

If the upload fails, publish the description without the local references, and give the user the paths of the images to drop into the request by hand. Then read the published description back: no local path is left in it.

Publish nothing without the user's confirmation, and never push: pushing stays the user's act.

## Step 10: Hand over

If nothing was published, tell the user why, and how to do it: paste `.pr-description.md` into the request description, or use the command above once the branch is pushed.

Then point to the review: `/review` for an independent agent review before pushing, or `/review-pr` once the request exists.
