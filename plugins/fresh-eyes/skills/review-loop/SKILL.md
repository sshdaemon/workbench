---
name: review-loop
description: Run review-fix rounds on the current feature branch, across every repo involved, until it's clean. Each round, a fresh-context code-reviewer subagent reviews the changes and says who can trigger each finding; clear findings get fixed automatically; judgement calls are batched into questions for the user, questions only real data can answer come with a query for the user to run, and the answers go into the feature's review-decisions ledger so no later review raises them again. Once the rounds are clean, a simplify pass removes what the change doesn't need. A commit gate hook blocks commits whose staged diff this skill has not approved. Use before committing, and when the user says "review loop", "review and fix", "/review-loop", or asks to clean up a branch before a pull request.
argument-hint: "[FEATURE] [--rounds N] [--min-severity medium] [--no-commit] [--no-simplify] [--model-mutants]"
---

# Review loop

Run this in the session that wrote the code. The independence comes from the reviewer subagent, which starts with a clean context every round. You, the orchestrator, fix and triage.

## 0. Set up

1. **Profile:** find the project profile, `.claude/fresh-eyes.md`, in the working directory or the nearest parent folder that has one. Read all of it. It names the repos, where docs and ledgers live, which checks may run, and the project's own rules. Where this skill and the profile disagree, the profile wins. With no profile, work on the current repo alone with the defaults given below, and tell the user a profile would make the loop fit the project (format: `${CLAUDE_PLUGIN_ROOT}/PROFILE.md`).
2. **Feature:** take it from the argument (a ticket id or a feature folder name). If there isn't one, infer it from the branch name and the feature folders the profile's "Docs" section describes. Confirm with the user only if the inference is ambiguous.
3. **Repos:** from the profile's "Repos" section, include each repo (and any worktree of it the user mentions) that is on the feature branch or has commits or changes for this feature. Default: the current repo. Fetch each base branch first and always diff against the fetched remote base, never a local copy of it, which may predate merged pull requests. Default base: the remote's default branch.
4. **Docs:** find the feature's spec docs (requirements, design) where the profile says they live. If there are none, go on without and tell the reviewer.
5. **Ledger:** the path the profile gives for the feature's decisions ledger. Default: `docs/reviews/<feature>.decisions.md` in the repo. If it doesn't exist, create it from [ledger-template.md](ledger-template.md).
6. **Already merged?** For each repo, check whether the branch's pull request is merged (`gh pr list --head <branch> --state all`). Where merges are squashed, a merged branch still diffs as if it were new, and new commits on it would go nowhere. If it is merged:
   - Review scope is the merge or squash commit's files as they are now on the base branch: `git diff <commit>^ <commit> --name-only`, then read those files at the fetched base.
   - Fixes go on a new branch cut from the up-to-date base, never on the merged branch. The working tree has to be clean first; if it isn't, ask the user (stash, or make a worktree).
   - Tell the reviewer the feature is already merged, give it the commit, and ask it to review the current code of those files, not a diff.
7. **Defaults:** `--rounds 4`. The minimum severity is `low` in round 1 and `medium` from round 2 on. Fixes stay uncommitted across rounds; one commit per repo happens at the end (step 4) unless `--no-commit` is passed. Never push, open pull requests or merge unless the profile says the loop may.
8. **Pre-commit run:** when invoked because you're about to commit (or a commit was blocked), tell the reviewer to focus on the uncommitted changes and use the rest of the branch diff only as context. Earlier commits already passed a loop.
9. **Machine checks:** read the profile's "Machine checks" section, if it has one. Each check has a kind (`static`, `mutation` or `shared-code`), the repos it applies to, the command to run and where its report lands. Before round 1, confirm each tool is installed the way the profile says; if one isn't, tell the user and go on without it.
10. **Model mutants:** off unless `--model-mutants` was passed or the user asked for them. They need a mutation check whose tool takes authored mutants, and the profile's commands for it (propose, check, run, the budget, which lanes may run). With them on, step 1a runs them from round 2 on, for each repo that has that check, and the loop runs at least two rounds (step 2). Without the profile's commands, tell the user and go on without them.

11. **Clients:** read the profile's "Clients" section, if it has one. It says which client calls which part of each server repo, and which checkout of a client to read when the feature has no branch there. For each client, pick the checkout: the feature's own branch or worktree when the client is in scope, otherwise the one the profile names. A checkout is a folder, plus a ref when the folder's working tree is not what should be read (the profile names a remote branch: fetch it, and pass the folder with that ref). The reviewer and the simplifier get these as read-only references and read at the ref with `git show` and `git grep`. With no such section, findings can't be checked against a client; go on without.
12. **Production data:** read the profile's "Production data" section, if it has one: who runs a query against real data and how, the rules a query follows, and the data facts file where answers are kept. With no such section, data questions still go to the user, and the answers live only in the ledger. It may also name a query runner (an MCP server, such as query-gate, that queues read-only queries for the user to approve and run); with one, data questions go through it on the connection the profile names (step 1f).

13. **Waiting data questions:** list the ledger's `pending-data` entries. For one whose `data_question` has a `request` (it went through the query runner), read that request from the runner the way step 1f says, and settle it if it has an answer; mention the ones still open there by count, with the runner's page. Repeat the entries with no `request` to the user at the start, since an answer often comes in a later run than the one that asked.

## 1. Each round

### a. Machine checks

Every round, before the reviewer, for each repo in scope, run the checks from step 0.9 that apply to it, in the profile's order. Run slow ones in the background and wait for them. Print each tool's one-line summary. Keep reports out of the repo, in the folder the profile names.

If a check fails to run (as opposed to finding something), quote the error to the user and go on without it for that repo. Don't fix the tool mid-review, unless the repo under review is that tool.

The checks cover the whole branch plus uncommitted work, so in a pre-commit run their findings can sit in earlier commits. The reviewer still focuses on the uncommitted changes (step 0.8).

**Model mutants** (when step 0.10 turned them on), from round 2 on, after the repo's mutation check has finished, in the same report folder so their results join its report:

- **Round 2:** run the profile's propose command. Start this plugin's `mutant-author` subagent (`fresh-eyes:mutant-author`) in the foreground with the placeholders file, the spec doc paths, the ledger path, the profile's budget as the profile words it (a count and any note on where to spend it) and the answers path. Run the profile's check command on the answers, which judges them without running tests; if it rejects any, or can't read the answers file at all, send the rejections file or the error message to the same author once and check again. Then run the profile's run command on the answers, in the background, and wait for it. Answers still rejected are left out; give their count in the summary.
- **Round 3 on:** run propose again, then the run command on an answers file with no mutants (`{ "mutants": [] }`). The tool runs the mutants cached from earlier rounds, so kills of tests added for model survivors are confirmed without new authoring. Lines that fixes added get no model mutants.

Print the run's one-line summary next to the other checks'. A failed propose or run is handled like a failed check: quote the error and go on without model mutants.

### b. Review

Start this plugin's `code-reviewer` subagent (`fresh-eyes:code-reviewer`) in the foreground. Give it the profile path, the feature name, the repo, base and branch list, the doc paths, the ledger path, the round number and the minimum severity. Also give it each report from step a, labelled with its kind and "machine-found", the client checkouts from step 0.11 and the data facts file from step 0.12. From round 2 on, also list the finding ids fixed in the previous round and ask it to confirm those fixes hold, and name the ledger entries that are `pending-data`, so it doesn't report those again. Don't pass your own opinion of the code, and don't filter or summarise the reports yourself.

### c. Filter

Drop every finding that matches a ledger entry (same symbol or location and concern) and has no `reopens`. The reviewer should already do this; this second check is the safety net. Keep a count of what you dropped for the round summary.

### d. Triage

For each remaining finding, re-read the code yourself.

- **False positive** (the claim is wrong): don't fix it. Record it in the ledger as `rejected` with the reason. You're the author and biased, so if you're not certain, send it to the user instead.
- **Auto-fix:** `needs_decision: false`, confidence high or medium, a clear fix that stays within the spec. Fix it. When two fixes do the job, take the one that leaves less code.
- **`trigger: api-only`** (the server accepts it, no client sends it): check the reviewer's `trigger_evidence` yourself. If a client does send it, treat the finding as `client` at the severity it would then have. Otherwise never auto-fix it with handling inside the code: ask, with "Leave as is" first and one validation at the boundary as the other option. A security or data-corruption finding is not softened this way.
- **`data_question`** (the finding depends on rows nobody has proved exist): look in the data facts file for an answer first, and with a query runner in its history too (search by the table and the question): a measured result there for the same statement counts like a fact. With one, settle the finding by its `means` and record the fact's date in the entry's `data`. Without one, it goes to the user as a data question (step f), not as a fix. Don't write the fix before the answer.
- **Ask the user:** everything else, including anything that changes user-visible behaviour, contradicts or extends the spec, involves a real trade-off, or reopens a ledger entry.
- **From a mutation check** (the finding cites a survivor id or an untested file): a weak assertion or uncovered line in changed code is auto-fixed by adding or tightening a test, never by changing the code under test; then confirm the kill the way the profile says. A model survivor is triaged the same way, but its kill is confirmed by the next round's cached run; only when no further round will run, confirm it with the profile's command for that. An equivalent mutant, or code the reviewer judged not worth a unit test, is asked, with "Leave as is" first. An untested file is asked: add a unit test, or accept the coverage another test lane gives. Put the survivor id or `<file>#untested` in the ledger entry's `where`.
- **From a static check** (the finding cites a rule finding id): a complexity finding is never auto-fixed, since splitting a function is a judgement call; ask the user, with "Leave as is" first when the reviewer judged it acceptable. A bug finding is auto-fixed when the fix is obvious, otherwise asked. Put the finding id in the ledger entry's `where`, so the next round's reviewer can match it. When a finding is left as is or rejected, also mark it accepted in the tool, if the profile says how, so later runs stop reporting it until its code changes.
- **From a shared-code check:** always asked. The options are to record a decision that allows the change, or to keep the change local to the feature.

### e. Fix

Apply the auto-fixes. Follow each repo's `CLAUDE.md` / `AGENTS.md` and the profile's conventions. Run the checks the profile allows (typecheck, the relevant unit tests). Never run a command the profile forbids. If a fix breaks tests and you can't resolve it quickly, revert it and move the finding to "ask the user".

### f. Ask

Batch every "ask the user" item for the round into one `AskUserQuestion` call, with up to 4 questions per call; use more calls if needed. Each question is one finding. Its header is the finding id. The question text is the claim plus one line of evidence. The options are the fix options, plus **Leave as is**. The user can type a reason through "Other". If they pick "Leave as is" without a reason, ask once for a short why; the ledger needs it to hold.

Then apply the fixes they chose.

**Data questions** go last, after everything else in the round is fixed and asked, in one message rather than a question dialog, since the answer is a query result. For each: the finding id and claim, the `ask`, the query in its own code block, and what each outcome means. Check the query first: it only reads, returns counts and no personal data, and follows the profile's "Production data" rules; rewrite it if not. A measurement question is the exception: its query is the changed statement itself, to run under `EXPLAIN` or to time, and what comes back is the plan or the duration, never its rows. Never run it yourself against real data unless the profile says the loop may. Don't stop for them: the user may need a while to run a query, and later rounds and the simplify pass don't depend on the answers. Record each one in the ledger as `pending-data` as soon as it is asked, with its whole `data_question` (the `ask`, the query, its `source` and the `means`), the severity it was reported at and its fix options, so a later run can settle it without the finding in front of it; a finding in that state doesn't count as open for the stop rule (step 2) or for the simplify pass (step 3). Carry on, repeat the open questions with the final report, and approve (step 4) only once each has an answer. For a measurement question, look at the question's `source`: when the statement was written by hand, capture the one the code generates yourself where the profile's checks allow it (a query log, the builder's own output in a test); otherwise hand it over labelled as a draft, with the capture steps and any placeholder the user has to fill in. The user answers each one with the result (counts, the plan or the duration, not rows), or with "assume it's real", "assume it isn't" or "later". A result or an assumption settles the finding by its `means`: record it as `rejected`, or send it back through triage (step d) at the severity `means` gives, where it is auto-fixed or asked like any other finding. A fix made from an answer that came after the rounds stopped gets one review before approval, the way step 3.6 does it: the reviewer with the focus "only verify these fixes", at minimum severity `medium`, not counted towards the limit. Step 3.6's revert rule does not apply: if that review finds a problem, fix it and verify once more, and if the second review still finds something, ask the user instead of approving. "Later" records it as `deferred`, with the `ask` and the query in the entry's `data_question`, so the commit doesn't wait for it and the question can be found again.

**Through a query runner** (step 0.12), the questions go to the user as one batch on the runner instead of in a message, once each query passes the same check. Propose them in the order they should be answered, on the profile's connection, each with the finding id and a short claim as its title, the `ask` as its purpose, its `means`, `source: "captured"` for a statement captured from the code or `"draft"` for one written by hand (then put the method that builds it and how to capture the real statement after the `ask`), and `{ tool: "review-loop", feature, finding, ledger }` as the origin with the feature as a tag. A query with a placeholder only the user can fill can't go as it is: ask for the value in chat first, or send that one in chat. Tell the user in one line that the batch waits on the runner's page, record each question as `pending-data` with the runner's request id in its `data_question.request`, and carry on without waiting. During the rounds, read requests only with the runner's read that doesn't block (query-gate's `get_result`), never its wait (`wait_result`), whatever the runner's own guidance says. Read every `pending-data` request before each later round's review. A `done` run whose result answers the `means`, or the user's answer without running (`assume-real`, `assume-not`, `later`), is the answer as above. Everything else goes to the user in chat with the error or comment: a run that is `failed` or `cancelled`, a result that doesn't answer the `means`, a comment on a query still waiting, or a request skipped or withdrawn with no answer. When an entry is settled some other way (an answer in chat, a fact, a fix that removed the code), `withdraw` its request so it doesn't stay on the page. Once the rounds and the simplify pass are done and requests are still open, tell the user they wait on the page, then wait for them with the runner's wait (query-gate's `wait_result` on their ids, called again on timeout) and settle each answer as it comes. A comment on a query still waiting can't wait, since the user won't run a query they question: `update` the query when the comment says plainly what to change, otherwise ask in chat at once, then go back to waiting. Everything else that goes to chat, and any settled finding that triage sends to the user, is collected until nothing is open and asked about in one message. After the reply, settle those and wait again for any still open, before approving (step 4).

### g. Record

Update the ledger:

- Add an entry for each decision (`accepted-as-is`, `fixed:<option>`, `deferred`, `out-of-scope`, `rejected`) with the location, the concern and the reason given. Auto-fixes go in as `fixed` too, so a later reviewer doesn't push back towards the original code.
- Add a one-line `// intentional: …` comment only when the code itself looks wrong without it, such as a deliberate workaround or a gotcha. Don't add one to explain why something from the spec is missing or different; the ledger covers that.
- A finding left alone because no client can trigger it is `accepted-as-is`, with the client `file:line` that rules it out in `why`. If that client code later changes, the reason no longer holds and the finding reopens.
- A data answer goes in the entry's `data` field: the date, the result, and whether it was measured or assumed. When the profile names a data facts file and the answer was measured, add a line there too (date, question, result, where the query is), so the next feature doesn't ask again. For an answer from the query runner, take that line from the runner's rendered fact, which leaves rows out, and name the request where the query is. An assumption stays in the ledger alone: the facts file is read as proof. Counts only; nothing personal goes in either file.
- Append the round summary (see step 5) to the ledger's Rounds section.

## 2. When to stop

Stop when any of these is true:

- A round returns no findings at or above the minimum severity after filtering, other than ones that are `pending-data`. With model mutants on, round 1 never stops the loop: round 2 runs them, then the usual rule applies.
- The round limit is reached.
- The same finding comes back after being fixed twice. That's a design question, so ask the user.

## 3. Simplify

Every fix adds a little, and each round's reviewer sees the code fresh, so nobody in the rounds looks at what the change has grown into. This pass does, once, after the rounds stopped cleanly. Skip it with `--no-simplify`, and when the rounds ended with findings still open (a `pending-data` one doesn't count).

1. **Scope:** the whole branch, or only the uncommitted changes in a pre-commit run (step 0.8). For an already merged feature, only the fixes this loop made.
2. **Propose:** start this plugin's `simplifier` subagent (`fresh-eyes:simplifier`) in the foreground with the profile path, the feature, the repo, base and branch list, the scope, the doc paths, the ledger path, the client checkouts, the first and the last round's static reports and the last round's mutation report. Don't tell it what you think is bloated.
3. **Filter:** drop a proposal that matches a ledger entry (a simplification already declined). One with `touches` is always asked, and so is one that removes something an entry's `why` relies on, whether or not the simplifier named the entry.
4. **Apply** without asking when all of these hold: `behaviour: same`, `covered: yes`, you re-read the code and its callers and agree nothing needs what goes, it doesn't change how a database statement is built (same rows can still mean a different plan), and it isn't shared code a machine check guards. Apply one proposal at a time and run the checks the profile allows after each; if one breaks, revert that proposal and ask instead.
5. **Ask** the rest the way step 1f does, with **Leave as is** first: anything with `behaviour: changes`, uncovered lines (offer "add a test, then simplify" where a test is cheap), a `simpler-design` proposal, or one you doubt.
6. **Verify:** if anything was applied, run the static check again and start the reviewer once more with the focus "only verify that these simplifications kept behaviour", listing them, at minimum severity `medium`. This round doesn't count towards the limit. If it finds a problem with a simplification, revert that simplification rather than patching it: a patched simplification is the growth this pass exists to remove.
7. **Record:** each applied proposal as `fixed:simplified`, each declined one as `accepted-as-is` with the reason, and each one reverted in step 6 as `rejected` with the verify finding as the reason, so no later review pushes the code back either way or tries the same removal again. Where an applied proposal renamed or moved something an older entry names, update the name or path in that entry's `where` (and in its `why` only for a pure rename), keeping its id and adding the date. Never reword an entry whose `why` relied on something that is now gone: that reason no longer holds, so the entry is re-decided with the user. Append `Simplify: X proposed, Y applied, Z asked, R reverted, net −N lines` to the ledger's Rounds section.

## 4. Approve and commit

The commit gate hook of this plugin denies `git commit` in any repo covered by a profile unless `<git-dir>/review-loop-approved` holds the SHA-256 of the exact staged diff. Only write it when the loop stopped cleanly, the simplify pass, unless skipped, is done, and no ledger entry is still `pending-data`: the last round found nothing at or above the minimum severity, or every remaining finding has a ledger decision from the user. If the round limit hit with findings still open, don't approve; ask the user.

For each touched repo, as separate commands (the hook checks the index before the command runs, so it denies a commit that has any other command in front of it, apart from one `cd <repo> &&`):

1. Stage explicitly: `git -C <repo> add <files>`. Never `git commit -a`, and never pass paths to `git commit`: the gate approves the index, so the commit must take the index as it is. Run the commit as its own command, `git -C <repo> commit ...`, so the gate can tell which repo it is for. Leave out unrelated changes such as a stray lockfile, and mention them.
2. Approve: `git -C <repo> diff --cached --binary | shasum -a 256 | cut -d' ' -f1 > "$(git -C <repo> rev-parse --absolute-git-dir)/review-loop-approved"` (where `shasum` is missing, use `sha256sum` in its place). Check the marker is not empty.
3. Commit, following the profile's "Commits" section for the message. Default: a short imperative subject, and a body only when the why isn't obvious. Skip this if `--no-commit` was passed; the approval then waits for the user's own commit.

Any change to the staged diff after approval (a new fix, a re-stage) invalidates it, so approve last. Only prefix a commit with `SKIP_REVIEW_LOOP=1` when the user explicitly says to skip the review for that commit.

## 5. Report

After each round, print one short line: `Round N: X found, Y dropped by ledger, Z auto-fixed, W asked, fixes +A −B lines`. The line counts are that round's fixes alone (`git diff --shortstat` before and after, plus the lines of new untracked files, which it doesn't count), so a review that keeps adding code is visible. After the simplify pass, print its line too. At the end, give:

- the commits made (hash and repo), or why nothing was approved
- the rounds run and why the loop stopped
- what was fixed, grouped by repo
- what the simplify pass removed
- anything left open or deferred, with each data question still waiting for an answer. While any is waiting, the report says "not approved, waiting for these data answers" in place of the commits, and a short closing line with the commits follows once they are settled
- the test and typecheck status, with any failures quoted

Link to the ledger. Keep it brief; the detail lives in the ledger.
