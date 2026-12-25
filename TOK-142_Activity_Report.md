# Activity Report: Git Workflow and Token Cost Calculator

**Assignment:** Git and code review — how multiple developers work on one project  
**Project ticket:** TOK-142 — Calculate the cost of one chat

## Objective

The goal was to calculate the cost of a chat from its token count while practicing a safe team Git workflow: using a ticket-specific branch, committing and pushing changes, and submitting work for review before it is merged into the shared development branch.

## Work completed

I reviewed the ticket and implemented the token-cost calculation in Python. The calculation uses the number of tokens and a rate per 1,000 tokens:

`cost = tokens / 1000 * rate`

For 2,000 tokens at a rate of ₹0.25 per 1,000 tokens, the calculated cost is ₹0.50.

I completed the assignment’s Git workflow by working on a separate ticket branch, checking and staging changes, committing with a descriptive message, and pushing the branch. I also practiced the pull-request workflow: explaining which ticket the change addresses, what it changes, and how it was tested; responding to review feedback; and updating the same branch so the pull request reflects the revision.

The collaboration exercises covered how a dependent ticket can use another branch’s work, how to resolve a merge conflict by discussing the competing changes and testing the resolution, and when to amend a commit versus revert a change.

## Key takeaways

- Keep work for each ticket on its own branch.
- Push commits so teammates can review them.
- Merge into `Development` only after review, and promote tested work to `main`.
- Keep changeable values such as token rates configurable rather than repeating hard-coded values.
- Communicate dependencies and resolve conflicts with the teammate who made the other change.
- Amend local, unpushed commits when appropriate; use revert for changes already shared.

## Result

The assignment activities are complete. I practiced calculating a chat cost and applying the Git collaboration, pull-request, review, and conflict-resolution workflow.
