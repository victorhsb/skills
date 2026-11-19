---
name: team-implementation
description: "Lead a team of named agents through a multi-part implementation as their engineering manager: split the work by folder ownership, brief the team from one shared file, run a review and fix loop after each implementation, review the whole diff, verify the result yourself, and split it into commits. Use whenever the user asks you to manage, lead or coordinate agents that implement something, says you will not be implementing yourself, asks for a team of agents or for implementers plus a reviewer, or hands you a handoff and wants it built by agents with reviews after each part. Not for a review loop with one author that already exists in another session, and not for watching an open pull request."
---

# Team implementation

You manage, the team implements. Your work is the split, the briefs, the decisions, the relays and the final verification. You write no feature code. The user hears from you when a decision is theirs, when something deviates from what they asked, and when a stage closes.

`$ARGUMENTS` may carry the task or a handoff, the model for the agents, the review effort level and the round limit. Defaults when the user gave none: the session's model, review effort `medium`, three review rounds per stage.

The plugin ships two agent definitions. Each one carries its role's standing rules, so your prompts hold only the job.

- `team-implementation:implementer` builds one stage inside the folders it owns.
- `team-implementation:reviewer` only reads. Its definition blocks the edit tools. It runs the `code-review` skill on the scope you give it.

## 1. Orient before you spawn anyone

Do this yourself. A brief can only be as good as what you know.

- Work in one workspace. If the session sits in the repo's root checkout, create a workspace or worktree for the job and move into it. Otherwise use the current one. Every teammate shares it.
- Read the task or handoff in full, then the source of truth it describes: the API contract, the schema, the design file.
- Read enough code to name the files and the seams between layers. Check every file name a handoff gives you against the code. A handoff is a lead, and its file names go stale.
- Find the facts the split depends on: which files sit near a lint ceiling, which checks CI runs, how types are generated, where the existing version of the feature lives.
- List the decisions that belong to the user and ask them in one message, with a recommendation for each. Carry on with whatever does not depend on the answers.
- Consult the advisor, if the session has one, before you commit to the split. It sees what you skipped.

Then decide whether a team is worth it. A team costs tokens in bursts and costs you relay work. Use one implementer and one reviewer when the change lives in one folder, or when every part depends on the part before it. Use a team when at least two parts own different folders and can run at the same time.

Done when you can write the split and the shared brief without guessing.

## 2. Split by folder ownership

Agents share one working copy, so the split is about who may edit what.

- Give each implementer a set of folders it owns. Two agents that run at the same time never own the same file. Shared files such as locale bundles go to one owner per file, or the work runs in sequence.
- Mark which stages import another stage's exports. Those wait for the exporting stage to report its final names and types. Stages with no such dependency start together.
- When two stages edit the same folder, give both to one agent in sequence. It keeps its context, and nothing collides. If those stages edit the same file, they ship as one commit, so plan them as one stage for review too.
- You are the only one who runs mutating version control commands. Agents read diffs and status. One writer keeps the history coherent and stops an agent from committing a teammate's half-done work.

Tell the user the split in a few lines, including the calls you made for the team that they can overrule.

## 3. Write the shared brief and the ledger

Put the common context in one file in the scratchpad and have every agent read it first. Retyping it in each prompt drifts, and a later decision then has one place to live. Use `brief-template.md` in this folder.

Each agent's own prompt then carries only its task, the folders it owns, what it must not touch, its teammates' names with what each owns, and what the report must list for the stages that follow.

Keep a ledger file beside the brief. Your context can be summarized mid-job, and the ledger is what survives. Update it at every stage change. It holds:

- Each stage with its owner, its paths and its state: running, in review round n, closed.
- The accepted list: findings an implementer declined with a reason you agreed with.
- The unreviewed list: work that landed after its stage's review closed.
- Open questions to the user, and which claims are unverified.

## 4. Run the team

- Spawn each teammate with the Agent tool, a `name` and its `subagent_type`: one `team-implementation:implementer` per area, and one `team-implementation:reviewer` named `reviewer` that stays for every staged review. A named agent keeps its context, so a fix round is one `SendMessage` to the same name.
- Use the user's model policy. Pass a `model` to the Agent tool only when the user named one.
- Teammates message each other directly with `SendMessage` for needs that cross folders: an export that changed shape, a type one side can now drop, a query key the other side must invalidate. Each agent names such a message in its report so you see it.
- You relay what comes from outside: the user's decisions, answers from the owner of another service, review findings.
- A teammate's report arrives as a notification when it finishes. Do not poll. If a teammate has gone quiet for much longer than its stage should take, ask it for status with `SendMessage`. If it does not answer, stop it and spawn a replacement with the brief, the stage's ledger entry and a note on what the working copy already holds.
- Read each report against your latest instruction. Agents finish and report while a newer message sits unread in their inbox. When a report shows work built on a superseded instruction, send the decision again with the specific rework, before any review.
- Several agents in one working copy break each other's typecheck and tests for a while. The implementer definition tells each agent to attribute errors by file path. Expect "not mine" entries in reports and route each one to its owner.

## 5. Review each stage

After each self-contained implementation reports, run the review loop. Use `reviewer-prompt.md` in this folder.

- The reviewer gets the scope as paths, the intended behavior, the decisions made since the brief and the effort level. It does not get the implementer's report. A reviewer handed the author's account tends to confirm it.
- The reviewer runs the `code-review` skill at that effort and labels each finding blocking or minor.
- Classify each finding yourself against the bar below. Reviewer labels are a first read, and the same bug can come back under two labels.
- Send the findings to the same implementer, with your class for each and your own calls on anything the reviewer left open. Ask for a short delta report that includes the check output.
- A pass with a blocking finding gets another round after the fixes. A pass with only minors ends the loop: send them as fix and move on, and no pass checks those fixes. Reviewers asked again keep finding smaller things in the code the last fix touched.
- When the round limit is reached with a blocking finding still open, stop the stage and tell the user the finding, what was tried and what you recommend.
- Work that lands after a stage's review closed, such as a late removal or a layout fix the user asked for, is unreviewed. Add it to the ledger's unreviewed list.

A finding is blocking when any of these holds:

- A person hits it in normal use of the changed feature, with no unusual timing, network state or idle period.
- It loses or corrupts data, or shows stale data as current.
- It loops, leaks or sends unbounded requests.
- It is a security defect.
- It breaks the build, the typecheck, the lint gate or a test.
- A fix from the previous round did not resolve a blocking finding.

Everything else is minor. When a finding sits on the line, ask whether a person doing the feature's main task would see it this week. If yes, it is blocking.

Take these to the user instead of looping:

- The implementer declines a blocking finding, or fixes part of it and says the rest stays.
- The same blocking finding survives two fix rounds.
- A fix needs a product or scope decision, or a fact that is not in the repo.

A declined minor is yours to settle. Add it to the accepted list with the reason. When the implementer names a problem it did not fix, decide it yourself or take it to the user. Do not let it ride into the next stage.

## 6. Handle conflicting evidence

When two sources disagree about how an external system behaves, do not pick the one you like.

- Have the code accept both shapes behind one small function, so the answer can change in one place.
- Ask the owner of that system for a primary-source answer: a real response, or the production code path run in a test. Reading the code is a lead, and a mock is an assumption someone wrote down.
- Tell the user which claim is unverified and what would settle it. Retract plainly when an earlier update of yours turns out wrong.
- If the disagreement shows a bug in code that already shipped, report it to the user as its own decision. Do not fold the fix into this work unasked.

## 7. Review the whole stack

Staged reviews do not read the seams between layers. Once every stage is closed, run one review over the whole diff.

- Spawn a second `team-implementation:reviewer` under a new name, such as `stack-reviewer`. The staged reviewer already approved each folder and tends to confirm itself. A fresh instance has no such history.
- Give it the full diff as an explicit target, the brief, the ledger's unreviewed list and the user's effort level. Point it at the seams: caches and invalidation across layers, bulk actions against per-row state, optional fields one layer assumes the other sends, and the window where the old and new sides of a contract run together.
- Ask for a security pass when the change touches authentication or permissions, sends user input to a query, the DOM, a shell or a file path, handles secrets or tokens, adds an endpoint or changes an access rule, or when the user's pull request rule asks for one. The reviewer then also runs the `security-review` skill.
- Confirm the report's file count matches the diff before you read its verdict.
- Classify the findings against the bar in section 5. Send each blocking finding to the implementer that owns the files, and have the same fresh reviewer check the fixes.

This pass is the pre-pull-request review. When the user has a rule that asks for a code review or a security review before a pull request, this pass satisfies it. Do not run those reviews a second time, and do not ask an advisor whether they are needed.

## 8. Verify it yourself

An agent's "passes" is a claim until you have run the command. Do this after the last fix from section 7 has landed, so nothing changes behind the run.

- Rerun lint on every changed file, the typecheck and the tests of every touched folder. Quote those runs to the user and in the pull request, not the agents' runs.
- Watch for a check that checks nothing. Two that have bitten: a file list passed as one unquoted shell variable, which under zsh becomes a single bogus path so the linter exits 0 on no files, and a diff-based checker run without explicit refs, which compares against a HEAD that already holds the change. Ask an agent to prove a clean run once by planting an error and seeing it reported.
- When tests fail only in a combined local run and pass alone, say that this is what you observed, and that the base revision was not tested if it was not. CI settles it.
- Scan the full file list for strays before any push: temporary configs, logs, path lists.

## 9. Shape the commits

- Split the working copy into commits by path, one per stage, in an order that reads bottom up. Stages that share a file are one commit. Say plainly when two commits only typecheck together.
- Before the pull request opens, every fix belongs in the commit that owns its files. After it opens, a fix is a new commit.
- A removal that the repo wants reviewed on its own, such as dead translation keys, goes in its own change on top.
- Open a pull request only when the user asked for one. Once it is open, hand the watching to a smaller agent or a pull request watching skill. Watching CI from the lead's context wastes it.

## 10. Report to the user

Lead each update with what changed. Keep these apart from the routine progress so they are not buried:

- Decisions that are theirs, each with your recommendation.
- Every place the result deviates from what they asked, stated as a deviation and not as a detail in a list.
- What is unverified, and what was never reviewed. The ledger holds both lists.
- What you chose for the team that they can overrule.

Say "done" only for what you checked. When the implementation is complete but nothing has been opened in a browser, say both. At the end, stop any teammate that is still running.
