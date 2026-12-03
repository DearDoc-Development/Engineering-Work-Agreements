# Contributing to DearDoc: one page

Owner: Project Manager and QA Lead (named on the [release protocol page](https://github.com/DearDoc-Development/deardoc-engteam-wiki/blob/main/docs/team/processes/release-protocol.md)). Last reviewed: 2026-12-03.

You're helping build healthcare software. These steps keep patients' data safe and keep your work moving. If anything is unclear, ask your **sponsor**, the DearDoc engineer assigned to your ticket. Sponsors are assigned by rotation. In the `dev` repos (DashOne, Flow, AI Chat, DearDoc-BlogEngine and appointments-manager) there is no sponsor: ask the **Pilot**, the engineer on duty that week, who reads your code in the pull request to `main`, before it goes to production. Where this page says sponsor, in `dev` repos read Pilot, except where a step says otherwise.

This page follows the [release protocol](./README.md#release-protocol). If the two ever differ, the protocol wins.

## Three things you must never do

1. **Never use real patient data.** Not in an AI tool or prompt, a ticket, a pull request, a screenshot, or a test file. Use made-up names and numbers.
2. **Never paste passwords, keys, or tokens** anywhere: code, chat, or AI tools.
3. **Never work without a ticket.** No ticket, no pull request.

## Your change, step by step

1. **Start from the ticket.** It tells you what's needed and what the result should look like. If it doesn't, ask before you start. If it's a support ticket, use only its item id and the problem rewritten in your own words in your branch, commits, pull request and AI prompts: no patient, practice, clinic or client names, email addresses, phone numbers, account ids, links, screenshots, attachments or Salesforce case numbers. A ticket tagged `#fix` or `#fast-track` is high priority: it must be live within the working day (a `#fast-track` ready on a Friday goes out on Monday), so start now, and tell the Pilot (the engineer on duty that week) if it's at risk, and your sponsor too outside `dev` repos. Support tickets are `#fix` by default.
2. **Write a short plan** in the ticket: which files you will change, and how to undo it. For a `#fix` or `#fast-track`, three lines are enough: the change, the expected result, and the rollback. You only need to wait for approval if your change touches one of the restricted areas below.
3. **Create a branch.** In the `dev` repos that have switched to `dev`, branch from `dev`; otherwise, from `staging`. Repos without `staging` say what to do in their README. A `#fix` or `#fast-track` branches from `main`. Name it `<type>/<ticket-id>-<slug>`, like `feat/12345678901-new-button`. The ticket id is the Monday item id (Task ID or Bug ID), never the board id.
4. **Keep it small.** One ticket, one change, under 2,000 changed lines. Don't fix other things you notice; tell your sponsor. A feature too big for one pull request is split into several tickets under one `#epic` ticket. Then your code stays behind the feature's flag, which is off in production: new code does nothing until it has checked the flag on the server, and your pull request names the flag and has tests showing what happens with it on and off. A missing, empty or unknown value means off.
5. **Open a pull request** to the branch you started from (`dev` or `staging`; a `#fix` or `#fast-track` goes to `staging`, or to `main` in repos without `staging`; an `#epic` flag's turn-on, turn-off and cleanup PRs go straight to `main`) and fill in every section of the template. In `dev` repos, if your change isn't ready to go to production at any time, open it as a draft, or put it behind a feature flag that is off by default. "I didn't test this" is an acceptable, honest answer.
6. **Read Copilot's review.**
   - **Clean or Low:** you can merge. In the `dev` repos that have switched to `dev`, Derek, our merge agent, will merge it for you once it is running; until then, you merge it.
   - **Medium:** fix it, or reply explaining why not. Then merge.
   - **High:** you must fix it. Copilot reviews again, and a teammate approves (a Code Owner, in `dev`).
   - If you changed how something works (not only text, styling, layout, tests, or docs), your sponsor reads your code and approves before it merges. In `dev` repos there is no sponsor: the Pilot reads it in the pull request to `main` instead.
7. **Check it on staging.** End-to-end tests run on staging after every merge; in `dev` repos that have switched, after the daily promotion from `dev`. For now it is checked by hand: outside `dev` repos your sponsor checks it with you and records it in the pull request; in `dev` repos you check it yourself and record what you saw in the pull request. Either way, ask: does it do what the ticket says, and does everything around it still work?
   - If it fails, your change is **reverted** so it doesn't hold up everyone else, and you and the Pilot (the engineer on duty that week) are told. Fix it on a new branch and open a new pull request. A `#fix` or `#fast-track` is fixed straight away instead: every new commit goes in a new pull request to `staging`. In a repo without `staging`, there is no staging check: record in the pull request how you checked the fix.
8. **After merge, it waits for the release.** Your change goes to production together with everything else on `staging`. The Pilot checks and merges the pull request to `main`. You don't need to do anything. A `#fix` or `#fast-track` goes to `main` on its own: the same branch opens a pull request to `main` (in a repo without `staging`, your first pull request already goes there), and the Pilot reviews and releases it within the working day.
9. **After it's live, you get a message** in `#engineering_dev`, or as an update on your Monday ticket if you aren't in that channel, with the version tag and your tickets. Within 30 minutes, check your change in production through the UI, as a user, and note it on the ticket. Your sponsor confirms it was done.

## Working with AI tools

- Use only approved AI tools. Ask your sponsor for the approved list.
- Read what the AI wrote before you submit it. You're responsible for it.
- Say in the pull request how much was AI-generated. Nobody minds; reviewers just need to know.
- If the AI invents a function or package that doesn't exist, the checks will fail. That's normal. Ask it to use what's already in the codebase.

## Restricted areas need a Code Owner

Login and permissions, security rules, secrets, payments, anything that sends patient data somewhere, database migrations, deploy and CI settings, AI instructions, new outside services or packages, the AI chat, and telephony. If your change touches one of these, stop and tell your sponsor first. A Code Owner approves the plan before you write code, and approves every pull request.

## If something goes wrong

Tell your sponsor straight away. You can't break production from where you work, and a quick heads-up is always better than a quiet fix.

More: the [release protocol](./README.md#release-protocol) and the [Engineering Work Agreements](./README.md).
