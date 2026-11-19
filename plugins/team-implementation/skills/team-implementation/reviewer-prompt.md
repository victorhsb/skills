# Reviewer prompt templates

Spawn with `subagent_type: "team-implementation:reviewer"`. The definition holds the role: read-only, how to run the `code-review` skill, the blocking bar and the report format. Your prompt holds the scope, the intended behavior and the effort level. Do not give it the implementer's report.

## First review of a stage

Spawn one reviewer named `reviewer` at the start and reuse it for every staged review.

```
I am `team-lead`. You will review several changes in turn. This is the first.

Workspace: <path>. The work under review is <how to see it: the working copy diff, or a
revision range>. Get the diff with <read-only diff command>.
Background, read first: <absolute path of the shared brief>
Decisions made after that brief was written: <list, or none>

Effort level for the code review: <low | medium | high>.
Scope: ONLY these paths (other teammates are mid-edit elsewhere, ignore the rest):
- <paths>

What the change is meant to do: <intended behavior, as outcomes a person would see>.

Look hardest at: <three to six specific risks for this stage>.
```

## A later round on the same stage

Send it to the same reviewer by name:

```
Round <n> on <stage>, same scope and effort level.

What the implementer says it changed. Verify each against the code, do not take it on
trust:
- <finding>: <claimed fix>

Accepted, do not report again unless the code shows the reason is wrong:
- <finding>: <reason>

Look at what the fixes could have broken: <specifics>.
```

Fixes are where new defects come from, so always ask for a look at what the fix itself introduced.

## Correcting the brief mid-review

When a fact you gave the reviewer turns out unsettled or wrong, say so at once and say what not to report on:

```
Correction to this review's brief: <fact> is NOT settled. <What each source says.>
Do not report the choice itself as a finding. Do report <the adjacent risks that still
matter>.
```

## Whole-stack review

Spawn a second reviewer under a new name, such as `stack-reviewer`. Do not reuse the staged reviewer.

```
I am `team-lead`. Review one change across every folder it touches.

Workspace: <path>. Target: <explicit revision range or diff command>. It covers <n> files.
Background, read first: <absolute path of the shared brief>
Decisions made after that brief was written: <list, or none>

Effort level for the code review: <the user's level>.
Security pass: <yes, also run the security-review skill | no>.

What the change is meant to do: <intended behavior, end to end>.

Each folder had its own review. Read the seams between them: caches and invalidation
across layers, bulk actions against per-row state, optional fields one layer assumes the
other sends, and the window where the old and new sides of a contract run together.

Never reviewed, read these with care:
- <paths and what landed there after the staged review closed>

State the number of files you covered.
```
