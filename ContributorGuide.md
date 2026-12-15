# Contributing to DearDoc: one page

Owner: Project Manager and QA Lead (named on the [release protocol page](https://github.com/DearDoc-Development/deardoc-engteam-wiki/blob/main/docs/team/processes/release-protocol.md)). Last reviewed: 2026-12-14.

You're helping build healthcare software. These steps keep patients' data safe and keep your work moving. If anything is unclear, ask the **Pilot**, the DearDoc engineer on duty that week, named on the Monday release calendar and in `#engineering_dev`. There is no sponsor: your pull requests follow the same rules as everyone's.

This page follows the [release protocol](./README.md#release-protocol). If the two ever differ, the protocol wins.

## GitHub rules in short

1. **Every branch starts from `main`,** whatever the ticket's track.
2. **The Monday tag sets the track:** `#fast-track` or `#fix` is the Fast track; no tag is Regular. `#epic` marks the parent ticket of a large feature, whose parts are Regular.
3. **Only what can reach production is merged to `dev` or `staging`.** If in doubt, keep the pull request as a draft.
4. **Once it is in production, you check the result** within 30 minutes and record it on the ticket.

## Three things you must never do

1. **Never use real patient data.** Not in an AI tool or prompt, a ticket, a pull request, a screenshot, or a test file. Use made-up names and numbers.
2. **Never paste passwords, keys, or tokens** anywhere: code, chat, or AI tools.
3. **Never work without a ticket.** No ticket, no pull request.

## Your change, step by step

1. **Start from the ticket.** It tells you what's needed and what the result should look like. If it doesn't, ask before you start. If it's a support ticket, use only its item id and the problem rewritten in your own words in your branch, commits, pull request and AI prompts: no patient, practice, clinic or client names, email addresses, phone numbers, account ids, links, screenshots, attachments or Salesforce case numbers, or anything else that could identify a patient or a practice. A ticket tagged `#fix` or `#fast-track` is high priority: it must be live within the working day (a `#fast-track` ready on a Friday goes out on Monday), so start now, and tell the Pilot if it's at risk. Support tickets are `#fix` by default.
2. **Write a short plan** in the ticket: which files you will change, and how to undo it. For a `#fix` or `#fast-track`, three lines are enough: the change, the expected result, and the rollback. You only need to wait for approval if your change touches one of the restricted areas below.
3. **Create a branch.** Always branch from `main`, whatever the track. Never branch from `dev`, `staging` or someone else's branch: if your change needs code in the same repo that isn't on `main` yet, wait until it is. Code in another repo that isn't on `main` yet is fine only if your change works without it in production, for example behind a flag that is off in production and, in `staging`, on only for test accounts. A Regular pull request turns the flag on once that code is on `main`. Pull requests opened before [deardoc-engteam-wiki#22](https://github.com/DearDoc-Development/deardoc-engteam-wiki/pull/22) merged on 2026-12-11 keep their base: see "Branches already open" in the release protocol. Name it `<type>/<ticket-id>-<slug>`, like `feat/12345678901-new-button`. The ticket id is the Monday item id (Task ID or Bug ID), never the board id.
4. **Keep it small.** One ticket, one change, 2,000 changed lines or fewer (lockfiles and generated files don't count). Don't fix other things you notice; tell the Pilot. A feature too big for one pull request is split into several tickets under one `#epic` ticket. Then your code stays behind the feature's flag, which is off in production: new code does nothing until it has checked the flag on the server, and your pull request names the flag and has tests showing what happens with it on and off. A missing, empty or unknown value means off.
5. **Open a pull request** to `dev` in the `dev` repos that have switched to `dev`, and to `staging` otherwise (a `#fix` or `#fast-track` goes to `staging`, or to `main` in repos without `staging`; an `#epic` flag's turn-on and turn-off PRs go straight to `main`; its cleanup PR is Regular) and fill in every section of the template. If a Regular pull request conflicts with its target, merge the target into your branch and fix it there; from then on it can only go to that target. A `#fix` or `#fast-track` never merges `staging`: start again on a new branch from `main`, and ask the Pilot if the conflict can't be avoided. In `dev` repos, if your change isn't ready to go to production at any time, open it as a draft, or put it behind a feature flag that is off by default. "I didn't test this" is an acceptable, honest answer.
6. **Read Copilot's review.**
   - **Clean or Low:** you can merge. In the `dev` repos that have switched to `dev`, Derek, our merge agent, will merge it for you once it is running. Until then you merge it, or, once the `derek-gate` check runs there, you turn on auto-merge and GitHub merges it when the check passes (on a fork, the Code Owner who approved it does).
   - **Medium:** fix it and reply that it is fixed, or reply explaining why not. Then merge.
   - **High:** you must fix it. Copilot reviews again, and a Code Owner who isn't you approves.
   - **Make it approvable:** fix or answer each finding until Copilot can approve it under the rules. When it can't, a Code Owner who isn't you reviews and approves it: a High, a restricted area, High-Risk, a dependency or data change, over 2,000 lines, or a fork, on `dev` and on `staging`. On the Fast track, a data or size change makes the change ineligible instead; a dependency change or a fork still needs a Code Owner. A `#fix` or `#fast-track` also has one human review, by the Pilot on the pull request to `main`.
7. **Check it on staging.** End-to-end tests run on staging after every merge; in `dev` repos that have switched, after the daily promotion from `dev`. For now it is checked by hand: you check it yourself and record what you saw in the pull request. Either way, ask: does it do what the ticket says, and does everything around it still work?
   - If it fails, your change is **reverted** so it doesn't hold up everyone else, and you and the Pilot are told in `#engineering_dev`, with what happens next. Fix it on a new branch from `main`: re-apply your commits there (for example with `git cherry-pick`), never reuse the old branch, and open a new pull request. A `#fix` or `#fast-track` is fixed straight away instead: every new commit goes in a new pull request to `staging`. If it is reverted instead, start again on a new branch from `main`, with fresh commits. In a repo without `staging`, there is no staging check: record in the pull request how you checked the fix.
8. **After merge, it waits for the release.** Your change goes to production together with everything else on `staging`. The Pilot checks and merges the pull request to `main`, and you are tagged in `#engineering_deploy` when it is opened. You don't need to do anything. A `#fix` or `#fast-track` goes to `main` on its own: the same branch opens a pull request to `main` (in a repo without `staging`, your first pull request already goes there), and the Pilot reviews and releases it within the working day.
9. **After it's live, you are tagged in the release note** in `#engineering`, with the version tag and what shipped. Within 30 minutes, check your change in production through the UI, as a user, and note it on the ticket; the Pilot confirms you did. If you can't read a channel named on this page, the message comes as an update on your Monday ticket.

## Working with AI tools

- Use only approved AI tools. Ask the Pilot for the approved list.
- Read what the AI wrote before you submit it. You're responsible for it.
- Say in the pull request how much was AI-generated. Nobody minds; reviewers just need to know.
- If the AI invents a function or package that doesn't exist, the checks will fail. That's normal. Ask it to use what's already in the codebase.

## Restricted areas need a Code Owner

Login and permissions, security rules, secrets, payments, anything that sends patient data somewhere, database migrations, deploy and CI settings, AI instructions, new outside services or packages, the AI chat, and telephony. If your change touches one of these, stop: a Code Owner who isn't you approves the plan before you write code, and approves every pull request.

## If something goes wrong

Tell the Pilot straight away. You can't break production from where you work, and a quick heads-up is always better than a quiet fix.

More: the [release protocol](./README.md#release-protocol) and the [Engineering Work Agreements](./README.md).
