# Task lifecycle

Use the same lifecycle in Claude, Codex, Pi and dispatched work: Plan -> Implement -> Verification -> Complete.
A conversation ending, a released claim, a passing build or a merged change does not establish completion.

## Plan

Read the task, its notes, current Definition of Done (DoD), Verification and Next Steps before changing work.
Claim it from the worktree you will edit, using the actual session identity.
Before implementation, make every agreed outcome checkable in DoD, add an intent Verification check linked to each DoD item, and name the evidence that will prove it.
Preserve the owner's scope and existing evidence; do not replace obligations merely to make the task finish.
Populate Next Steps with the next one to three concrete actions before implementation.
Run `tuile work start <ID>` after the plan is ready; it records the implementation boundary and refuses a missing DoD, verification plan or next action.
For a parent plan, create separately assessable child outcomes early enough for the owner to review the approach; keep working actions on the active child.

## Implement

Update Next Steps as an action finishes, the approach changes, or execution pauses, replacing the whole list with the next remaining actions.
Attach proof to the task's Verification checks as work proceeds.
Run the narrowest relevant checks, and record the actual command, outcome, revision and evidence rather than claiming that tests passed in prose alone.
A file naming a test is not proof that the test ran successfully on this revision.
Keep code delivery evidence in the stock Git fields and read the task back after updating it.

## Verification

Pin the candidate at one recorded revision before verification; the repository itself is not globally frozen.
A separate session is optional: the implementing session may claim the assigned verifier child with its real identity, run checks and record results.
Implementer-owned Pi subagents still inherit the parent's identity; do not fabricate a reviewer session.
Run `tuile verify handoff <ID>` to create its assignment through the existing agent queue, and inspect `tuile verify status <ID>` before continuing or retrying.
For direct same-session verification, use `tuile verify handoff <ID> --same-session`, retain the original task claim, run the scoped checks and record actual proof before settlement.
This mode creates no child or dispatch request; another worker cannot take it.
For an already blocked assignment, use `tuile verify resume <ID> --same-session --resolution "Concrete resolution"` to preserve its evidence and budgets while continuing here.
The default dispatched route still requires its assigned verifier child.
External agents keep polling `tuile verify status <ID>` after handoff until the verifier records an outcome; do not end with an unobserved assignment.
If an assignment needs recovery, `tuile verify reconcile` reconciles pending assignments for the explicit repository without resetting their budgets.
With an unchanged contract, handoff retains a pending or running assignment even when source changes; reconcile does not repin it merely because newer code exists.
For an unstarted old snapshot that cannot satisfy the current evidence need, the authentic independent verifier claims its assigned child and settles blocked with the reason and next action.
After resolving the blocker, `tuile verify resume <ID> --resolution "Concrete resolution"` creates a new assignment if the recorded source revision or contract changed, preserving history and spent budgets.
An unchanged blocked candidate resumes the same assignment.
Inspect status rather than restarting implementation to bypass a verification tool refusal.
A repair returns to the original implementing session; it must not silently start a new Pi implementer.
For an active assignment, the verifier holding its child records check results and settles the original task with `tuile verify settle <ID> --assignment <ASSIGNMENT> --outcome pass|repair|blocked|adjudication`, including a reason when work remains.
The assignment's internal child is settled without another recursive verification handoff.
After acceptance, the accepting verifier may report a failed recheck with new proof and a reason without reclaiming the archived child; that exception cannot record another pass.
Give the reviewer the task's DoD, checks, proof and that revision, without the implementer's explanation of why the work is correct.
The assigned verifier-task holder, including the implementer, records pass, fail or justified not applicable results with proof.
Do not release and reclaim or change session identity to simulate independence.
Check a DoD item only after its linked checks prove it on the candidate revision.

Use the task's durable verification attempt history, not conversation memory, to track retries and repair rounds.
A restart, new chat, reviewer change or released claim never resets those limits.
Allow one infrastructure retry per handoff assignment when infrastructure prevents a valid result, on the same candidate revision; keep the failed attempt and its infrastructure reason.
A repaired candidate creates a fresh assignment with its own one-retry allowance, while the original task retains the total repair-round count.
An actual test failure or correctness finding is a repair, not an infrastructure retry.
After a failure, repair the work in at most five repair rounds for the original task across all candidate changes and restarts, recording each round and its findings before starting it.
Each repair creates a new fixed candidate revision and requires independent rechecks of the changed work and every earlier check its changes could invalidate.
Preserve prior results as history; never present results for an older revision as proof of the repaired candidate.
If the retry or repair allowance is exhausted, evidence cannot be obtained, or reviewers disagree about acceptance, record an explicit blocked or adjudication outcome with the reason and next action.
Leave the affected checks and DoD unresolved and hand the decision to the owner; do not loop indefinitely or claim completion.
After resolving an infrastructure blocker, use `tuile verify resume <ID> --resolution "Concrete resolution"` to resume that same assignment without resetting its counters.
Resume accepts blocked assignments; adjudication requires a new task-card Reply or an approving answer to its Inbox decision form.
For the form path, take `adjudication_form_id` from `tuile verify status <ID>` and publish a native form with that exact `id`, the task's current ID in `task`, and the original implementing session in `producer`.
Use one required `single_select` question with ID `decision` and two options with IDs `resume` and `hold`.
Give the options concrete labels, such as “Fix fixture” and “Hold landing”.
Use the existing `open` or `pictures` fields to show the work being decided.
Read the complete response and acknowledge it as usual, then run `tuile verify resume <ID> --same-session --resolution "Concrete resolution"` to take up an approved repair in the original session.
Resume records the selected label and submission ID in the task notes and clears the answered task-card request when verification proceeds.
A hold leaves the assignment in adjudication.
If the verification requirements have changed since adjudication, use a fresh task-card Reply for the changed requirements.
Use the task-card Reply for an older adjudication whose status has no form ID.
For an unchanged blocked assignment with a source-folder mismatch, `verify resume --recover-source --resolution "Concrete resolution"` requires the original implementing session and its task claim in the assignment's clean source worktree.
This narrow recovery rebinds the lifecycle source without changing the candidate, evidence or counters.

## Complete or hand back

Before a successful handoff, inspect all DoD and Verification results on the final revision, write the final summary and delivery fields, and clear Next Steps only when no agent action remains.
Testing means verification is pending; use In Review when human judgment is still required, according to the workspace's available statuses.
Older workspaces may use In Review for pending verification too.
Successful fixed-revision settlement marks fully verified, finished work Done using the existing completion guards; no extra Testing handoff is required.
Handing back in Testing or In Review, through `tuile work release` or a turn ending while holding the task, puts the final summary and PR field in the owner's Inbox; set those first and do not leave completed work awaiting the owner in In Progress.
Checking the final obligation alone can advance to verification handoff, not Done; passing settlement supplies the acceptance required for completion.
Done requires the retained obligations and recorded fixed-revision verification to be satisfied; a timer, housekeeping closure or delivery event is not acceptance evidence.

An unfinished handback is allowed: record what remains, why work stopped, the unresolved verification or decision, and the next concrete action in the task, then release with an unfinished-handback note.
Keep remaining actions in Next Steps and report the work as unfinished or blocked, never as completed delivery.
For a question or approval, use the task-linked Inbox form and keep ownership while waiting unless explicitly handing back.
Release the claim last, after completed delivery or an explicit unfinished handback.
