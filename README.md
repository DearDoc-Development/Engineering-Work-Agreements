# Engineering Work Agreements

The purpose of this repository is to provide a set of guidelines and best practices for the development of software projects at [DearDoc](https://getdeardoc.com/).

This document is a living document and will be updated as the team grows and the company evolves.

**The [release protocol](#release-protocol) is the rule for tickets, branching, review, testing, release and rollback. It replaces any older rule in this repository.**

## Table of Contents

- [Engineering Work Agreements](#engineering-work-agreements)
  - [Table of Contents](#table-of-contents)
  - [Project Management](#project-management)
    - [Agile](#agile)
    - [Cronos](#cronos)
    - [Tools](#tools)
  - [People](#people)
  - [Release protocol](#release-protocol)
    - [The five rules](#the-five-rules)
    - [Roles](#roles)
    - [The route of a change](#the-route-of-a-change)
    - [Restricted areas](#restricted-areas)
    - [Full documents](#full-documents)
  - [Source Control](#source-control)
    - [Branching](#branching)
    - [Commits](#commits)
    - [PR and Deploy Mandatory Steps](#pr-and-deploy-mandatory-steps)
      - [Team commitments](#team-commitments)
      - [Versioning](#versioning)
      - [Mandatory steps](#mandatory-steps)
      - [Rollback, urgent fix and break-glass](#rollback-urgent-fix-and-break-glass)
  - [Cloud and Infrastructure](#cloud-and-infrastructure)
  - [Claude Code Setup](#claude-code-setup)
  - [Project Documentation](#project-documentation)
  - [Modifications](#modifications)

## Project Management

This section outlines key practices for effective project management at DearDoc.

### Agile

We predominantly adopt [Agile methodologies](https://agilemanifesto.org/) to manage our work, adapting our approach based on team preferences and project demands.

At DearDoc, we primarily utilize two Agile methodologies: [Scrum](https://www.scrum.org/) and [Kanban](https://www.atlassian.com/agile/kanban). The choice between Scrum and Kanban depends on the specific requirements of the project as well as team dynamics.

**Key Differences**:

- **Scrum:** Operates on fixed-duration cycles known as sprints, with defined roles (Product Owner, Scrum Master, Development Team) and ceremonies (Sprint Planning, Daily Standup, Sprint Review, Sprint Retrospective). Scrum focuses on regular cadences and defined deliverables.
- **Kanban:** Focuses on continuous workflow with no set time frames for iterations. It emphasizes ongoing delivery without predefined roles or formal ceremonies.

So, while Scrum is more structured and prescriptive, Kanban is more flexible and adaptive, useful for a continuous task such as maintenance or projects developed by individual teams. The choice between the two depends on the project requirements and team dynamics.

### Cronos

For feature development we use one-week **Cronos cycles** — a structured methodology for AI-augmented engineering. Cronos is the build cadence: it organises the work. Code ships through the [daily release](#release-protocol), not at the end of the cycle. The full framework documentation lives in [`cronos/`](./cronos/).

**Quick reference:**

| Day | Phase | Focus |
|-----|-------|-------|
| Monday | Initialization | Tickets, file-level plans with rollback, architecture decisions |
| Tue–Wed | Vibe Coding | Iterative AI-assisted implementation |
| Thursday | Validation | Automated testing, security scans, QA on staging |
| Friday | Finalization | Documentation, polish, cycle review |

**Key rules:**

- Every change has a file-level plan, with its rollback, in the Monday ticket. A `#fix` needs three lines: the change, the expected result, the rollback.
- Approval before code is needed only for [restricted areas](#restricted-areas), and the approver is a Code Owner.
- Friday is a cycle review, not a ship or hold decision.
- A team may ask someone to validate risky work. This is optional and is not a release gate.
- Cycles can span multiple repos. Coordinate via a shared Epic in Monday.com. Each PR maps to one ticket.

See [`cronos/README.md`](./cronos/README.md) for the full methodology, roles, and requirements.

### Tools

- **[Slack](https://slack.com/):** Our primary tool for team communication.
- **[Monday.com](https://monday.com/):** Utilized for managing projects and facilitating collaboration. It allows teams to create task boards, assign responsibilities, track progress, and integrate with other tools, effectively supporting both Scrum and Kanban methodologies.
- **[Google Drive](https://drive.google.com/):** Used for storing and sharing project documentation, reports, and other files.

Monday.com is integral to project management at our company, providing a customizable platform suitable for diverse project needs. So, everything regarding the project management should be handled through Monday.com.

## People

Agile methodologies guide us in defining roles and responsibilities within project teams, emphasizing clarity but not hierarchy.

Regarding people management, every team member should have a touching point with another team member in the company, usually a team leader or a project manager. Some of the shared responsibilities are:

- **Role Clarity:** Understanding individual roles within the team.
- **Alignment with Company Vision:** Awareness of the company’s vision and mission.
- **Responsibilities:** Clear definition of what is expected from each team member.
- **Career Growth:** Opportunities for professional development including training and career paths.
- **Goal-Oriented Performance:** Focus on achieving specific, measurable goals.
- **Feedback and Evaluation:** Regular coaching and feedback sessions to foster growth and improvement.
- **Holidays and Time Off:** Clear guidelines on holidays, time off, and work-life balance.

**Development is fostered through**:

- **Regular 1-on-1s:** Scheduled weekly and quarterly, these sessions are dedicated to personal development and are distinct from regular project management activities.

**Tools**:

Our tool for handling personal development is [Ninety](https://www.ninety.io/). Using the [EOS](https://www.eosworldwide.com/) methodology, we run meetings with a clear agenda and goals. Manage Rocks and To-Dos, and have a clear view of the company's vision and mission. This tool is also helpful for evaluations, with tools such as [People Analyzer](https://www.eosworldwide.com/people).

## Release protocol

Owner: Project Manager and QA Lead (named on the [release protocol page](https://github.com/DearDoc-Development/deardoc-engteam-wiki/blob/main/docs/team/processes/release-protocol.md)). Last reviewed: 2026-12-14.

Two tracks (Regular, and Fast track / Fix), two checkpoints, and large features shipped in parts behind a flag (`#epic`). It applies to every repo that deploys to customers. The `dev` repos (DashOne, Flow, AI Chat, DearDoc-BlogEngine and appointments-manager; listed in [`dev` repos](https://github.com/DearDoc-Development/deardoc-engteam-wiki/blob/main/docs/team/processes/release-protocol.md#dev-repos)) add a `dev` branch in front of `staging`. Where it differs from an older rule in this repository, the protocol wins. Outside contributors should start with the [Contributor Guide](./ContributorGuide.md).

**The route in short:**
- **Regular, `dev` repos:** ticket → plan → branch from `main` → PR to `dev`, only if it can reach production at any time (otherwise a draft) → CI and the Copilot verdict (Checkpoint 1), then Derek merges → a workflow opens the promotion to `staging` with a candidate tag and the Pilot approves it → E2E → PR from `staging` to `main`, approved by a person (Checkpoint 2) → message and verify within 30 minutes → rollback if it fails.
- **Regular, other repos:** ticket → plan → branch from `main` → PR to `staging` → Checkpoint 1 → staging check → release PR from `staging` to `main`, checked by the Pilot or an engineer with no change in it (Checkpoint 2) → daily release → message and verify.
- **Fast track / Fix, repos with `staging`:** branch from `main` → PR to `staging` → Copilot finds no High → E2E → the same branch to `main`, reviewed and deployed by the Pilot within the working day → `main` merged back → message and verify.
- **Fast track / Fix, repos without `staging`:** branch from `main` → PR to `main` → Copilot finds no High → the author records how they checked it → the Pilot reviews and deploys it within the working day → message and verify.
- **Large feature (`#epic`), every repo:** parent ticket and major release plan → each part a Regular PR, released with the flag off → once every part is in production, a `#fast-track` flag PR straight to `main` turns it on for the internal demo practice, and a later one for every customer → a runtime switch, a `#fix` flag PR, or a rollback followed by that PR turns it off → the flag is removed within 30 days.

The [In force today](https://github.com/DearDoc-Development/deardoc-engteam-wiki/blob/main/docs/team/processes/release-protocol.md#in-force-today) table says which parts exist yet. Until a `dev` repo has its `dev` branch, dev environment and branch rules, it follows the "other repos" route.

### The five rules

1. **No ticket, no pull request.**
2. **Nobody pushes straight to `dev`, `staging` or `main`,** and nobody deploys from a laptop. One interim manual step exists today: the backend rules deploy (a backend's Firestore and Storage rules), run by the Pilot as part of the release. See [In force today](https://github.com/DearDoc-Development/deardoc-engteam-wiki/blob/main/docs/team/processes/release-protocol.md#in-force-today).
3. **Nobody ships their own change alone.** AI reviews the code; a second person authorizes the release.
4. **No real patient data outside production.** Not in dev, staging, tickets, PRs, screenshots, test files, or AI tools.
5. **Data changes can't be rolled back.** Add first, remove in a later release.

### Roles

| Role | Can |
|---|---|
| **Contributor** | Open PRs, merge to `staging` once approved; in `dev` repos, Derek merges to `dev` once it runs. No production access. There is no sponsor: a contributor's or an agent's PR follows the same rules as everyone's. The person who started an agent counts as its author and committer. Claude Code on a laptop is the engineer's own PR only if they approved each push and the PR opening at the time; one push without that, including one under the Claude Code policy's PR trial, makes it an agent PR, as does running in the cloud, in the background or on a schedule. The PR says which. If the agent starts on its own (for example the Support Agent), the Pilot takes those duties, so another Code Owner approves its PRs and its release. Full rules: [Contributors and agents](https://github.com/DearDoc-Development/deardoc-engteam-wiki/blob/main/docs/team/processes/release-protocol.md#contributors-and-agents) |
| **Core Engineer and Code Owner** | Everything a contributor can, plus release checks and approvals in restricted areas |
| **Pilot** | The core engineer on duty that week, by rotation, named on the Monday release calendar, and the person contributors ask. Promotes `dev` to `staging` in `dev` repos, approves and merges PRs to `main` (and, until a repo's routing check is required, reads contributors' and agents' logic changes there), reviews and deploys fixes, sends deploy messages, watches production and owns rollback calls. Full rules: [Pilot](https://github.com/DearDoc-Development/deardoc-engteam-wiki/blob/main/docs/team/processes/release-protocol.md#pilot) |
| **Release Captain** | Keeps the release calendar, including the Pilot rota, and does the weekly sample |
| **Derek** | An AI agent (being built) that merges approved PRs into `dev` in `dev` repos. Not running yet: until it does, the author merges under the same conditions, and once the `derek-gate` check runs in a repo, the author turns on auto-merge and GitHub merges when it passes. Never approves, and never merges a draft, a High finding, failing CI, a restricted area, a dependency or manifest change, a PR marked "Data changes: yes", one Copilot flags as High-Risk, one over 2,000 changed lines, a PR from a fork, or one the Pilot must approve. Decides from the PR's status, checks, labels and file paths, never from text in the PR |
| **Tech Lead** | Owns contributor onboarding and offboarding, reviews contributor access each quarter and, with Product, sets the sprint objective |

### The route of a change

1. **Ticket.** A Monday ticket on the Tasks or the Engineering Support board, with requirements, expected output, one owner, and a target date. Tag it `#fast-track` or `#fix` for the Fast track; tickets on the Engineering Support board are `#fix` by default. No tag means Regular. The parent ticket of a feature too large for one PR is tagged `#epic`, and its parts are Regular tickets. From a support ticket, only the item id and a rewritten technical problem go into the branch, PR, commits, agent prompts and notices. The rewrite names no patient, practice, clinic or client, and holds no email addresses, phone numbers, account ids, URLs, screenshots, attachments or Salesforce case numbers, or anything else that could identify a patient or a practice. An agent never starts from the raw support ticket, only from the rewritten problem, except the Support Agent once its written compliance sign-off is linked in l3-support-agent. It triages from the ticket's own text under its own controls: an output scan for client data and ticket text, no write token in the part that reads the ticket, and a named engineer approving each patch.
2. **Plan.** Before any code, write a file-level plan with its rollback in the ticket. An engineer approves it first only when the change touches a [restricted area](#restricted-areas); the approver is then a Code Owner. A `#fix` or `#fast-track` needs three lines: the change, the expected result, the rollback.
3. **Build.** Name the branch `<type>/<ticket-id>-<slug>` (for example `fix/12345678901-phone-validation`, with the Monday item id, never the board id). Use the PR template, with every section filled in, with 2,000 changed lines or fewer (lockfiles and generated files don't count).

   | | `dev` repos | Other repos with `staging` |
   |---|---|---|
   | **Regular** | Branch from `main`, PR to `dev` | Branch from `main`, PR to `staging` |
   | **Fast track / Fix** | Branch from `main`, PR to `staging` | Branch from `main`, PR to `staging` |

   Every work branch starts from `main`, whatever the track. A change that needs code not yet in production waits until that code reaches `main`: never branch from `dev`, `staging` or another work branch. The wait applies within one repo. A change may use code in another repo that isn't on `main` yet only if it works without that code in production, for example behind a flag that is off in production and, in `staging`, on only for test accounts. A Regular PR turns the flag on once that code is on `main` (an `#epic` flag follows the release protocol's turn-on steps). If a Regular PR conflicts with its target, merge the target into the branch (no rebase) and resolve it there; from then on the branch goes only to that target. If a `#fix` or `#fast-track` PR conflicts with `staging`, never merge `staging` into its branch, because the same branch goes to `main`: start again on a new branch from `main`, with the fix written so it applies cleanly to `staging` too. If it can't be, the Pilot decides. A reverted change is re-landed on a new branch from `main` by re-applying its commits (for example with `git cherry-pick`), never by reusing the old branch or adding commits on top of it, so the new PR shows the whole change. Repos without `staging` follow their own README or CLAUDE.md, and open PRs to `main`.

   **Branches already open.** PRs opened before v1.8 was published ([deardoc-engteam-wiki#22](https://github.com/DearDoc-Development/deardoc-engteam-wiki/pull/22), merged 2026-12-11) keep their base and their branch name; the ticket id goes in the PR description. A stack of them merges bottom-up, one PR at a time, never as one combined PR, and each with a merge commit, not a squash. Once the PR below has merged, the author retargets the next one by hand to its usual target: `staging`, `dev` in a switched `dev` repo, or `main` in a repo without `staging`. Retarget it before the branch below is deleted, or GitHub closes it. If its diff then shows the change below, or it conflicts, the author merges that target into the branch. Size and Code Owner rules apply as usual. A Regular branch cut from `staging` can stay: its PR to `staging` shows only its own change. A `#fix` or `#fast-track` branch not cut from `main` starts again from `main`. If the fix is already on `staging`, its new PR to `staging` may show no change: merge it anyway, then open the PR to `main`.
4. **Checkpoint 1: AI code review.** CI runs (typecheck, lint, tests, build, secret scan) and Copilot reviews with the DearDoc instructions.

   | Copilot's verdict | Regular | Fast track / Fix |
   |---|---|---|
   | Clean or Low | Merge (Derek, in `dev`) | Merge to `staging` |
   | Medium | Fix it and reply that it is fixed, or answer it with a reason. Then merge | Merge to `staging` |
   | High | Fix it. Copilot re-reviews. Then a Code Owner who isn't the author approves | Moves to Regular |
   | Restricted area | A Code Owner who isn't the author must approve | Moves to Regular |
   | Data or schema change, or over 2,000 lines | As above | Moves to Regular |
   | Dependency or manifest change, or a PR from a fork | As above | A Code Owner who isn't the author must approve |

   Until Derek runs, the author merges to `dev` under the same conditions; once the `derek-gate` check runs, the author turns on auto-merge instead. A fix that moves to Regular in `dev` repos is retargeted to `dev`. A Medium is answered only by a person's reply, never a bot's, also when it is fixed.

   Contributors and agents follow the same rules. The author makes the PR approvable by Copilot. When Copilot can't approve it under the rules, a Code Owner who isn't the author reviews and approves it: a High, a restricted area, High-Risk, a dependency or data change, over 2,000 lines, or a fork, on `dev` and on `staging`. On the Fast track, a data or size change makes the change ineligible instead; a dependency change or a fork still needs a Code Owner. A `#fix` or `#fast-track` also has one human review, by the Pilot on the PR to `main`, who reads the code.
5. **Test.**
   - **`dev` repos, Regular** (once a repo has switched to `dev`): a PR to `dev` is only opened when the change can reach production at any time, complete or behind a feature flag that is off by default; otherwise it stays a draft. Merging deploys to the dev environment. Monday to Thursday at 16:00 Madrid, and at 17:00 ET when the Pilot asks, a workflow tags `dev` `rc-YYYY.MM.DD.N` and opens the promotion PR to `staging` from a `promote/rc-YYYY.MM.DD.N` branch cut at the tag, so later merges to `dev` wait for the next promotion; the Pilot approves and merges it, and E2E runs. If it fails, the whole promotion is reverted on `staging` and only the failing change on `dev`, and every committer in the promotion and the Pilot are told in `#engineering_dev`: the failing change's author fixes it on a new branch from `main`, with fresh commits, and the other changes come back with the next promotion. The next promotion reverts that revert and merges `dev` in one PR, so the changes that were fine come back and `staging` never holds the culprit on its own.
   - **Other repos, Regular:** merging deploys to staging, and E2E tests run after every merge. Until the testing agent exists, the author checks by hand against the ticket and records what they saw in the PR. If it passes, the change waits on `staging` for the next release. If it fails, it is reverted from `staging` straight away, the committer and the Pilot are told, and the author fixes it on a new branch from `main`, with fresh commits, and a new PR.
   - **Fast track / Fix:** after the merge to `staging`, E2E (or the manual check) runs. If it fails, fix it straight away, with every new commit in a new PR to `staging`; or, if it will take long, revert it and start again on a new branch from `main`. Pass or fail, the committer and the Pilot are told: a failure in `#engineering_dev`, a pass in `#engineering_deploy`. The PR to `main` uses the exact commit that passed on `staging`; keep the branch until it merges. Repos without `staging` record in the PR how the fix was checked instead.
6. **Checkpoint 2: release check.** The PR to `main` is a release from `staging`, a fix branch, an `#epic` flag PR, or a rollback's revert. The Pilot, if they have no change of their own in it, checks that:
   - every change matches its ticket, nothing else is in it, and nothing from a support ticket beyond its item id and rewritten problem is in a branch name, PR, commit or notice; a fix's PR to `main` holds only its own commits, with no merge of `dev` or `staging`;
   - each change was approved by Copilot or a person in its place, no High finding is open, and restricted areas have Code Owner approval;
   - E2E passed on the exact staging commit being released, or, for a fix, the E2E status on the fix's head; for a release from `staging`, every fix on `main` has been merged back; a PR that skips `staging` (a rollback's revert, or a flag PR) is exactly that and nothing else; for an `#epic` flag PR, the evidence is the staging check recorded on the `#epic` ticket;
   - each change has its rollback written, and data changes add first, remove later;
   - for a `#fix` or `#fast-track`, you read the code now: it is the one human review;
   - no `#epic` flag's production value changes except in its own turn-on, turn-off or cleanup PR, or when a core engineer turns it off with a runtime switch; every part behind a flag names it and has tests for both states; after a rollback of a flagged feature, the next deploy is its turn-off PR;
   - until the repo's routing check is required, you read every contributor's or agent's logic change in it.

   A change written by an agent you started counts as your own, and so does a revert you ran. Then they approve and merge. If the Pilot has a change in it, another core engineer approves; if every core engineer has one, two of them approve. A person always approves a PR to `main`, because `main` deploys to production even when a feature is off.
7. **Deploy.** Releases run **Monday to Thursday**: at 16:00 Madrid in repos without `dev`, and after the promotion's E2E passes in `dev` repos. A `#fix` or `#fast-track` is deployed by the Pilot within the Pilot's working day, unless they find a High finding or a blocker. Right after it deploys, the Pilot merges `main` back into `staging` (and `dev`). If the Pilot declines it, it is reverted from `staging` the same day. There are no Friday deploys except `#fix` changes and rollbacks: a `#fast-track` ready on a Friday goes out on Monday. Each production deploy, release or fix, is tagged `vYYYY.MM.DD.N` on `main`; promotions get `rc-YYYY.MM.DD.N`. Rollback goes to the last `v` tag before the bad deploy (tags are not live yet; they are being set up).
8. **Message and verify.** Every PR opened, merged or closed and every deploy is announced in `#engineering_deploy`, tagging the Pilot and the committers; a PR to `main` lists the changes it carries. After every production deploy, a release note goes to `#engineering` with the version tag and what shipped, tagging every committer, and ends "ATTENTION: This version will be under review for the next 30 minutes." Failed CI or E2E on `staging` or `main`, and reverts on `staging`, go to `#engineering_dev`. Anyone who can't read a channel gets the message on their Monday ticket. The Pilot sends the release note by hand until the Notifier does it (being built). Within 30 minutes each committer confirms the change in production and records it on the ticket; contributors verify through the UI, and the Pilot confirms that contributors and agents did.

**Large features behind a flag (`#epic`).** For a feature that doesn't fit in one PR of 2,000 changed lines or fewer. Each part is a Regular PR, released with the flag off in production, and branches from `main` once the part it builds on in the same repo is in production; parts never take the Fast track. While it is off, new code does nothing before checking the flag on the server: no patient-data reads, no writes, no outside calls, no messages. A missing, empty or unknown value means off. A new collection behind a flag is server-only: clients reach it only through the server, and security rules deny them access to it whether the flag is on or off. Each PR names its flag and has tests for both states. Before the turn-on, the whole feature is checked on staging with the flag on and recorded on the `#epic` ticket. Once every part is in production, the ticket's owner, with Product's OK, opens a `#fast-track` flag PR straight to `main` that turns it on for the internal demo practice, and later another for every customer; the Pilot deploys each one. If the feature touches a restricted area, a Code Owner also approves each flag PR and the Pilot is present. Settings name only the demo practice's account, never customer accounts. Any core engineer can turn it off, with a runtime switch if the feature has one, or a `#fix` flag PR, or a rollback; after a rollback, the turn-off PR is the next deploy, because `main` still has the flag on. The flag is removed from the code within 30 days of being on for every customer, in a Regular cleanup PR, never the value before the code. Full rules: [Large features behind a flag](https://github.com/DearDoc-Development/deardoc-engteam-wiki/blob/main/docs/team/processes/release-protocol.md#large-features-behind-a-flag-epic).

**If it fails, roll back.** See [Rollback, urgent fix and break-glass](#rollback-urgent-fix-and-break-glass).

### Restricted areas

These always need an approved plan, Code Owner approval on every PR, and the Pilot present at deploy. Copilot does not approve them, Derek does not merge them, and they never take the Fast track, except an `#epic` flag PR.

- Login and permissions, `firestore.rules`, `storage.rules`
- Secrets handling
- Where patient data is sent
- Payments and billing
- Database migrations
- Deploy and CI configuration: `.github/`, `firebase.json`, `.firebaserc`, Terraform, IAM
- AI review and agent instructions: `CLAUDE.md`, `AGENTS.md`, `REVIEW.md`, `*.instructions.md`
- New third-party services, SDKs, AI tools, or runtime packages
- The AI chat's prompts, model, tools, or what it says to patients
- Telephony (Twilio, Bandwidth)
- Derek's own code, configuration and credentials

### Full documents

- [Release protocol: core](https://github.com/DearDoc-Development/deardoc-engteam-wiki/blob/main/docs/team/processes/release-protocol.md) (private wiki; needs access to the DearDoc-Development organization)
- [Release protocol: full reference](https://github.com/DearDoc-Development/deardoc-engteam-wiki/blob/main/docs/team/processes/release-protocol-full.md) (private wiki)
- [Contributor Guide](./ContributorGuide.md): one page for outside contributors

## Source Control

This chapter describes how source control works with the release protocol: branching, commits, and pull requests.

All the code should be stored in a source control system. We will use [Github](github.com) as our source control system.

Every project should be created under our company Github account, [DearDoc](https://github.com/DearDoc-Development).

### Branching

When working in a project it is important to follow a branching strategy that allows for a clean and organized codebase.
We follow the [route of a change](#the-route-of-a-change) in the release protocol:

- `staging` is always releasable, because every release ships all of it. `main` is production. Once switched, `dev` repos also have `dev`, which receives regular work and has its own environment.
- Create every branch from `main`, whatever the track. Other repos follow their own README or CLAUDE.md. Name branches `<type>/<ticket-id>-<slug>` (for example `feat/12345678901-new-button`, with the Monday item id, never the board id). The `<type>` uses the commit types below.
- Commit to that branch and push it regularly.
- Open a pull request to `dev` in `dev` repos that have switched to it, otherwise to `staging` (a fix goes to `staging`, or to `main` in a repo without `staging`), using the template. Only the release train's `promote/` branch goes from `dev` to `staging`. Keep it to 2,000 changed lines or fewer. In `dev` repos, a PR to `dev` that isn't ready for production at any time stays a draft.
- Merging deploys to that branch's environment. In `dev` repos that have switched, a workflow opens the promotion from `dev` to `staging` and the Pilot approves it; elsewhere the change waits on `staging` for the daily release.
- The PR to `main` comes from `staging`, a fix branch, an `#epic` flag PR, or a rollback's revert. The Pilot, or an engineer with no change in it, checks and merges it. Merging deploys to production. After a fix, `main` is merged back into `staging` (and `dev`).
- Some protections are in force today and some are being set up. See [In force today](https://github.com/DearDoc-Development/deardoc-engteam-wiki/blob/main/docs/team/processes/release-protocol.md#in-force-today) for which is which. Until a control exists, follow the rule by hand (see [In force today](https://github.com/DearDoc-Development/deardoc-engteam-wiki/blob/main/docs/team/processes/release-protocol.md#in-force-today)).
- Admins can't bypass `main` today. Code Owner review is being set up. Branch protection applies to everyone, including administrators. The only way around it is [break-glass](#rollback-urgent-fix-and-break-glass).
- Customer-facing repos must have a `staging` branch and environment. A repo without one must add it. Until then it is an exception, tracked with a ticket. See [In force today](https://github.com/DearDoc-Development/deardoc-engteam-wiki/blob/main/docs/team/processes/release-protocol.md#in-force-today).
- Delete the feature branch after it is merged. Keep a fix branch until its PR to `main` has merged.
- `vanta_production` is not covered by the release protocol. Ask the Tech Lead how it applies to your repo before relying on it.

### Commits

When pushing changes to a repository we should follow some guidelines on how to write the commit messages and the granularity of them.

Regarding the periodicity of commits, we should commit often and in small chunks. This will allow for a cleaner history and will make it easier to understand the changes made to the codebase.

Regarding the commit messages, we should follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification. In this way we should have a semantic way of writing commit messages that will allow for automatic changelog generation and other benefits.

Every branch and every PR carries a Monday ticket ID. A ticket is mandatory for each PR.

The structure of a commit should have this structure:

```md
<type>[optional scope]: <description>

[optional body]
[Monday ticket ID - Format: "Item Name #123456" or just "#123456"]

[optional footer(s)]
```

The types of commits are:

- `BREAKING CHANGE`: a commit that has a footer `BREAKING CHANGE: <description>`. Describe the change and its rollback plan in the ticket. Releases are tagged `vYYYY.MM.DD.N`, so a breaking change does not change the version number.
- `feat`: a new feature for the user, not a new feature for build script
- `fix`: a bug fix for the user, not a fix to a build script
- `docs`: changes to the documentation
- `chore`: others changes that don't modify src or test files

Example:

```md
feat: new API endpoint to get user data, profile picture and email

Includes a database migration with a new model in the backend to handle the user data and a new endpoint to get the user data, profile picture and email.
```

### PR and Deploy Mandatory Steps

#### Team commitments

- `24h review`: if you are named as a reviewer, you must respond or hand the review to someone else within 24 hours.
- `Monday link`: every PR links its Monday ticket. Write the item number in the PR title or description (see the commit example). No ticket, no PR.
- `SOC2 Compliance`: branch protection is never disabled to speed up a deployment, except through [break-glass](#rollback-urgent-fix-and-break-glass).

#### Versioning

Every production deploy is meant to be tagged `vYYYY.MM.DD.N`. Version tags are not live yet; they are being set up. Commit types do not set the version.

#### Mandatory steps

Every change follows the [route of a change](#the-route-of-a-change): plan in the ticket, PR to `dev` or `staging`, Checkpoint 1 (CI and the Copilot verdict), the staging check or E2E, then the PR to `main` (Checkpoint 2) and the release.

- Required checks: the CI checks must pass on every PR.
- The author records the staging check in the PR. There is no separate QA reviewer role.
- Copilot's approval never counts on `main`. The release check on `main` is done by the Pilot, or by an engineer with no change in the release.
- **Restricted areas** (the [list above](#restricted-areas)) need an approved plan, Code Owner approval on every PR, and the Pilot present at deploy. Copilot does not approve them, and does not approve while a High finding is open. Derek does not merge them.

#### Rollback, urgent fix and break-glass

1. **Rollback.** Any core engineer redeploys the last production `v` tag before the bad deploy with the `rollback` workflow (being built; until it exists, the Pilot decides how to roll back). No approval is needed. Roll back first, investigate second. Then revert the change that caused it on `staging`, and on `dev` in `dev` repos, or the next release ships it again. Its committer re-lands it on a new branch from `main` only once the revert is on `main`. The revert also goes straight to `main`, as a PR that skips `staging`, and is the next production deploy.
2. **Urgent fix.** Use the `#fix` route: a ticket tagged `#fix` with three lines (the change, the expected result, the rollback), a branch from `main`, a PR to `staging` for Copilot and E2E, then the same branch to `main`, with one human review by the Pilot. It reaches production within the working day, unless the Pilot finds a High finding or a blocker.
3. **Break-glass.** Admin Bypass is disabled to meet SOC 2 requirements. Break-glass also covers urgent compliance fixes made in the console. They must be codified afterwards. For critical production outages (P0) where the standard flow is too slow, alert the #engineer Slack channel. If a branch protection rule must be temporarily modified by an Org Admin to resolve a catastrophic failure (extreme cases only):
   - Document the change in a Monday.com ticket.
   - Re-enable the rule immediately after the fix.
   - Hold a post-mortem to explain why the bypass was necessary, for the compliance audit log.
   - Name every use at the next standup.

## Cloud and Infrastructure

DearDoc serves healthcare practices and is bound by **HIPAA** and **SOC 2**, so cloud resources have their own set of agreements. They apply to anyone creating or changing infrastructure, not only to engineers. The full document is [Cloud Best Practices](./CloudBestPractices.md).

**Quick reference:**

- **Two tiers.** AWS and GCP only for production and anything holding real patient or customer data — those are the platforms covered by our BAAs, intrusion detection, centralized logging, and Vanta monitoring. Other platforms (Vercel, Railway, Supabase, etc.) are for prototypes and internal tools, with **no real data and no production credentials, ever**.
- **Ticket first.** Every resource change is approved in Monday.com before it happens. This is our SOC 2 change-management control.
- **Terraform, not the console.** Production resources are created as code. Console changes are for emergencies, documented after the fact and codified immediately.
- **Compliant by construction.** Encryption, least-privilege IAM, private-by-default networking, an owner tag, alarms, and explicit log retention ship in the *same change* as the resource — not as a follow-up cleanup.
- **Never deploy without telemetry.** A resource with no alarms is not production-ready and will fail Vanta. Alarms route into the existing notification channels; don't create new ones without a ticket.

If a compliance rule blocks your work, the answer is a ticket and a documented exception — never a silent workaround.

## Claude Code Setup

The Claude Code setup lives in the private [ai-toolkit](https://github.com/DearDoc-Development/ai-toolkit) repository. You need access to the DearDoc-Development organization to open it.

- [Org-wide CLAUDE.md](https://github.com/DearDoc-Development/ai-toolkit/blob/main/agents/org-claude.md): the instructions every DearDoc repository shares. [How to import it](https://github.com/DearDoc-Development/ai-toolkit/blob/main/skills/INTEGRATION.md#importing-the-org-wide-claudemd).
- [Claude Code guardrails](https://github.com/DearDoc-Development/ai-toolkit/blob/main/knowledge/claude-code-guardrails.md): how every engineer sets up Claude Code on their machine.

- **Approved tools only, no real patient data.** Use only approved AI tools. Never put real patient data in a prompt. Say in the PR how much of the change was AI-generated.

## Project Documentation

To maintain a standard structure while developing new projects, it is recommended to use the [Technical Documentation](./TechnicalDocumentation.md) file as a template for your project's README.md file. When a change alters the architecture, update the Architecture document in the same PR.

## Modifications

This document and every other file in this repository are living documents and will be updated as the team grows and the company evolves.

If you have any suggestions or want to propose a change, please open a pull request and submit it.
