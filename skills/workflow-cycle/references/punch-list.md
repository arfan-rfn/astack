# Punch list

What the user reports from the manual test after the hand-off is a punch list. Fix
each item in minutes, inside its own scope, on the build's branch. Review and ship run
every suite and CI check afterwards and catch the rest.

1. **Reproduce it once** on the running build with a screenshot, a measurement or a
   short script that shows the user's symptom. Run `diagnosing-bugs` only when that
   leaves the cause unclear.
2. **Fix it** on the build's branch, changing only the files the item needs. Report
   anything else you notice as a finding.
3. **Test the change:** a test at the nearest seam when one is quick to write, the
   changed files' own tests, and type and lint checks on those files. That is the
   whole test run.
4. **Check it** on the running build with one screenshot at the size the user
   reported, plus phone width for a layout fix.
5. **Commit.** Add one line to the state file (the report, the cause, the commit) and
   update the head revision in the review-and-ship prompt.
6. **Reply** with the cause in one sentence, the change, the screenshot and how to
   try it.

An item that needs a new interface, a shared component or a product decision goes to
the user with its size before work starts.
