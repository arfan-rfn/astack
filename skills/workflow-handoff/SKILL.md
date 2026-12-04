---
name: workflow-handoff
description: Report a finished build to the user ready to test, with running servers, manual test steps, screenshots, evidence, open items and the review-and-ship prompt. Use at the end of a build, before review and ship.
---

# Evidence handoff

Read the project instructions and the saved state, then write the handoff in this
order.

1. **Decisions made for the user.** Every choice the plan left open, with the reason.
2. **Manual test.** Start the dev servers if they are down, check each one answers
   and leave them running. List their URLs and the sign-in command, then numbered
   steps with accounts, inputs and the expected result.
3. **What was built.** A screenshot of every new or changed screen, at desktop width
   and at phone width where the layout differs, shown as images with the state each
   one shows, so the user can approve by looking or by testing. A build without
   screens shows one journey's real output.
4. **Changed.** Branch and head revision per repository and per release.
5. **Evidence.** Checks and journeys that ran, with results and evidence paths. Name
   any reused result and the revision it came from.
6. **Pending.** Unproven journeys, failing or unfinished CI, and proof that needs a
   provider, device or production, each with its next action.
7. **Review-and-ship prompt.** Save it beside the state file and show it in one
   fenced block, ready to paste into a new session: the plan, the branches and head
   revisions, known failing checks, the calls left to the user, and the stop before
   deploy. That stage starts on the user's word.

Honor the project's own summary format when it defines one.
