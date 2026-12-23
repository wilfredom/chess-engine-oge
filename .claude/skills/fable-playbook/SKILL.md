---
name: fable-playbook
description: What chess-engine-oge adds to a general working method (calibrated levels, the page test in the cloud, a public repo, checks, usage limits). Load before any multi-step build, fix, audit or review.
---

# Fable playbook

This file holds what the code and the docs can't tell you about working in chess-engine-oge: where the usual move is the
wrong one, what has to be true before a task counts as done, and which decisions belong to Will. `limits.md`, beside it,
covers the two limits that can end a session early. There's no `CLAUDE.md` here, so read `README.md` first, and follow
it when the two disagree.

## Before the first edit

1. This repo is public, so read the whole diff before every push.
2. There's no `package.json`. `node` runs the engine and its tools, and in a cloud container `bun` is at
   `/root/.bun/bin/bun`.
3. Say on the first line what the change does for Will: a better game against the bot, on a phone or a desktop. A faster
   search helps only if the levels still mean what they say.
4. Write down what will be true when the task is done and the command that will show it. A request names a deliverable,
   and the outcome behind it usually carries a requirement or two that the request left out.
5. Read the model and both usage windows before you offer or write a plan, and again at each commit
   (`limits.md`).

## Where the usual move is wrong

| You're about to | What happens here | Do this |
|---|---|---|
| Change the search or the evaluation | The skill levels were measured on this engine in about 24,000 games (`COLOPHON.md`), so their strength moves with it | Say in the report that the levels are out of date, or measure the pairs again with `tools/tuning/` |
| Install Playwright for the page test, as `tools/ui_test/README.md` says | A cloud container already has it, and another version doesn't find the container's browser | In `tools/ui_test/`, link it with `ln -s /opt/node22/lib/node_modules node_modules`, then run `SKIP_BVB=1 PLAYWRIGHT_BROWSERS_PATH=/opt/pw-browsers node test.mjs`. Don't commit the link |
| Test only through a web server | Opened from disk, Chromium runs the engine on the page's own thread, while Firefox and Safari use a worker | Check both ways in. The page test has a part for `file://` |

## Planning here

- **Hard to undo:** the names and ranges of the UCI options, which other chess programs store, and the rule that the
  engine stays one file. Write out the alternatives for those, and record the ones you rejected, each with its reason.
- **Will's to decide:** what a level should feel like, and any release. Put every open question into one message with
  the recommended option first, and name in the report any default you took.
- **Steps:** each one is a change, its check and a commit, so a session that dies after any of them loses nothing. Take
  one item from end to end before you run a batch.
- **A second reader:** a plan that's hard to undo is worth one fresh reviewer. Will hasn't agreed to that for this repo,
  so ask before the first one. Give a `general-purpose` Agent on `model` `opus` the request in Will's words and the path
  of the plan or the diff, and ask only for the gaps that would change the outcome. Check its riskiest claim yourself,
  and stop after one round.

## Checking your own work

1. **The request:** take it clause by clause and point at where each one is met. A clause that was quietly dropped
   passes every test, so this is the check that finds it.
2. **The run:** `node tools/perft.js` checks the move generator in about 2 seconds (18 positions, all passed on
   2026-12-22). The page test, with the server from its README running, passed 128 of 128 checks in 37 seconds without
   the bot-against-bot game.
3. **Breaking it:** revert the fix and confirm that the check fails, then try what breaks changes here: castling in
   Chess960, an en passant capture that uncovers a check, a promotion with a touch, and a draw by repetition.
4. **The neighbours:** a change isn't finished while another file still describes the old behaviour. Here that means the
   option list in `README.md`, and the tables in `COLOPHON.md`.
5. **The report:** say which claims you ran, which you read and which you inferred, and mark as unverified or cut the
   ones with nothing behind them.

## Hand-offs

Work crosses these on its way in or out, and each side assumes that the other one checks.

- **chessground** in `vendor/` is someone else's code under its own licence. Update it as a whole and never patch it in
  place.
- **fastchess** runs the matches behind the levels. It isn't in a cloud container, so a claim about strength there has
  no measurement behind it.

## When the task is an audit or a review

Most defects sit where one part hands work to another, so list those hand-offs first and treat the list as the scope. At
each one, compare what the doc says, what the code does and what the live state shows. A difference is a finding once
you've reproduced it, and only plausible until then. Rank the findings by their effect, with an illegal move first, a
wrong level next and the page last, end with what you didn't check, and record all of it before you fix anything, since
a fix made halfway hides the finding.

## When stuck

Run `perft` on the position first, which separates a wrong move from a wrong choice. After three attempts that end
"still broken", stop changing code, write down the assumption all three shared, and test that assumption on its own. If
it holds, ask Will one question that separates the explanations still standing.
