---
name: workflow-cycle
description: Route a feature, fix or release request to the right stage and installed skill by task size, from a vague idea through plan, build, proof, review, ship and deploy. Use at the start of any development request, and for what the user reports from a manual test.
---

# Development lifecycle

1. Read the project instructions and any plan or build-state file for this work.
2. Size the task with the tier table and name the tier in your first reply.
3. Run the first unfinished stage of that tier by invoking its skill.
4. End each stage reply with `Next: <skill>` and one reason. When the work outgrows
   its tier, name the new tier and continue from its first unfinished stage.

Report a skill that is not installed as missing. `workflow-setup` repairs it when the
user asks. Load `unslop` before writing prose.

## Tiers

| Tier | Fits | Stages in order |
|---|---|---|
| Trivial | One file, behavior unchanged | `build-check`, `gstack-ship` |
| Small | One to three files, behavior changes, no new interface | `diagnosing-bugs` for a bug, `tdd`, `build-check`, `review`, `gstack-ship` |
| Medium | A feature inside existing boundaries | `office-hours`, `autoplan`, `tdd`, `build-check`, `observability-and-instrumentation`, `review`, `workflow-verify`, `gstack-ship`, `land-and-deploy` |
| Large | A new boundary, interface or service, or an idea that takes more than two sentences to state | `grill-me`, `office-hours`, `autoplan`, `workflow-build`, `workflow-verify`, `workflow-handoff`, then in a later session `review`, a security audit, `gstack-ship`, `land-and-deploy`, `canary` |
| Punch list | What the user reports from the manual test of a handed-off build | [the punch list](references/punch-list.md), on the build's branch |

A repository without `CONSTRAINTS.md` runs `constraint-driven-development` once,
before its first build. Later features read the file.

`council` sits outside the tiers. Run it when the user says the word, for a second
opinion on a plan or a diff from three providers' models.

## Plan

- **Research first.** Find facts in the codebase and on the web yourself. Ask the user
  for product decisions only.
- **One decision at a time.** Ask each open decision as its own question, with your
  recommendation and the real cost of each option.
- **Plan reviews.** `autoplan` runs the CEO, design, engineering and developer
  experience reviews, so the plan is reviewed once. Run `plan-ceo-review`,
  `plan-design-review` or `plan-eng-review` alone when the user names it.
- **A later release of an approved plan** starts at plan review. It skips `grill-me`
  and `office-hours`.
- **Screens.** For UI work, show a mockup of every screen the plan touches and open it
  for the user. Building starts after the user approves the mockup.
- **Interfaces.** Use `codebase-design` and `api-and-interface-design` when the plan
  adds a module boundary or public interface.

The plan is ready when it holds numbered acceptance journeys with awkward inputs, the
public test seams, a prerequisites list, the release dependency order and the approved
mockups. Then write the build prompt for a fresh session, with
`/workflow-build <plan>` as its first line, show it, and stop.

## Who starts the build

The user moves the work from planning to building. Until then, change only the plan,
its notes and its mockups.

- **The start order.** A Large build starts when the user types
  `/workflow-build <plan>` (`$workflow-build` in Codex), a command only the user can
  run. When they ask for it in other words, such as "build this plan", reply with the
  command. A Medium build starts when the user tells you to build.
- **"Approved", "yes to all" and "go with your recommendation"** agree with what you
  put to the user. Record it in the plan, name what starts the build, and stop.
- **A question gets an answer, and the turn ends there**, also when it follows an
  approval ("approved, what next?").
- **"An easy v1" or "build it all" while the plan is open** sets the plan's scope.
- **A stage is skipped or a gate waived** when the user names that stage or gate.
  Record their exact words beside it. A question they left unanswered stays open.

## Build and prove

- **Large builds** run in the fresh session where the user typed `/workflow-build`.
  Smaller tiers build in the current session with `tdd`.
- **Bugs.** Run `diagnosing-bugs` and get a command that fails on the bug before
  changing code. For a written root cause, write up what that run found.
- **Proof.** `build-check` runs the repository checks until green. `workflow-verify`
  walks each journey on the real CLI, API, browser or device and records the
  evidence. Passing unit tests leave the journeys unproven.
- **Stop for the manual test.** Finish the build with `workflow-handoff` and wait.
  What the user reports from that test is the Punch list tier: fixed in minutes, with
  the full suites left to review and ship.

## Review, ship and land

Each of these stages starts on the user's word for this release.

- **Review.** Run `review` on the real diff. Fix accepted findings, rerun the affected
  checks and journeys, and send findings outside the release to the project's TODO
  list. One review round and one fix round.
- **Security audit.** For a Large release, audit the diff and the code it touches for
  security problems. Handle the findings as review findings.
- **Ship.** Run `gstack-ship`. In the same turn, on a repository with CI configured, run
  `babysit-pr` on every pull request from the moment it opens, and stop watching when
  every check on its head commit has finished. Ship is done when each pull request has
  green checks on its head commit or sits in a repository with no CI. Fix a failing
  check and a real defect a review bot has posted by then, and rerun the checks and
  journeys the fix touches. Send other bot findings to the project's TODO list. Report
  a red check as red.
- **Land.** Run `land-and-deploy` in the project's deploy order, for example the API
  before its clients. Confirm the deployed revision and one live journey, then run
  `canary`. Report pending store releases and missing production proof.
- **Clean up.** After the merge, remove the worktrees and branches this work created.

## Lessons

When the user corrects a workflow miss, fix the rule in the astack source with
`workflow-maintain`. An edit to an installed copy is lost on the next update.
After a release, or when the user asks what to improve, `workflow-maintain` runs a
retro on the recent sessions.

Matt Pocock's `handoff` passes work to another model or tool. `workflow-handoff`
reports a finished build to the user.
