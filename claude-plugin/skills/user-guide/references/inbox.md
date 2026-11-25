---
summary: Answer agents' questions, review what they made, and clear what is waiting on you.
---

# Inbox

The Inbox holds whatever an agent needs from you: an answer, a decision or a review.
It shows one card at a time, most urgent first: questions whose agent will stop waiting soonest, then agents blocked on you, then the rest.
If an agent said how long it will wait, the card shows the time left and what the agent will do without you.

Open the Inbox page with `g5`.
When an agent needs you, its card also floats over the page you are on, so you can answer without leaving your work.
**Keep beside the page** docks it as a pane.

## Answer a question

A card offers the answers the agent expects as buttons.
Pick one with its number key, or type your own reply and press **Send**.
The agent gets it at once and carries on, even if you answer after a restart.

- **Skip** (`s`) appears on optional questions.
- **Answer in chat** opens the agent's conversation instead.

A picture on a card opens all the card's pictures together; ‹ › or the arrow keys step between them.
Click a spot to circle it, or drag to box an area, and write a note for each mark.
When you close the pictures, the marked ones and their notes go with your answer.

## Review work an agent handed back

A task an agent hands back waits here as a card that says "Ready for your review".
The card names what the agent did and links its pull requests.

- **Write a reply** to ask for changes.
  The agent picks the task back up, and its next handback brings a new card.
- **Dismiss** (`e`) clears the card without changing the task's status.
  The agent does not ask about that task again.
- **Open the task** shows the task and its pull requests.

A task never has two review cards waiting.
A task still in progress sends nothing, and neither does an agent still waiting on work it started in the background.
Work that has already landed sends nothing either.

A review request about a pull request waits until there is something to try.
It comes into the Inbox once the pull request merges and the build you run has it.
Until then it is in no list and counts toward nothing.

## Approve a pull request

A pull request that carries your "needs me" label waits here as a card with its number and title.
**Approve** (`1`) adds your approval label on GitHub after a few seconds to undo; **Open on GitHub** (`2`) shows the change first.
Each workspace chooses the two labels: [Approve pull requests from the Inbox with a GitHub label](pull-request-approval-case-study.md) sets it up from start to finish.

## Set a card aside

| Key | Action |
|---|---|
| `z` | **Later**: back in an hour, tomorrow at nine, or next Monday at nine |
| `e` | **Dismiss**: clear it for good, unanswered |
| `m` | **Move** it onto a task |
| `←` `→` | Previous or next card |

On a trackpad, swipe a card left for Later and right for Dismiss.
Each of these can be undone for four seconds with **Undo** (`u`) from the line at the foot of the window.
A card leaves once you answer or clear it, wherever you did, and the next waiting card takes its place.

The open icon in a card's header opens the task, page or pull request the card is about.

## Find what is waiting

The Inbox page lists what is waiting, grouped by workspace, with past items after them.
A past item shows again only when you pick its row.

For a system notification as well, turn on Settings › General › **Notify me when an agent needs me**.

## From a terminal

Agents publish questions with `tuile form`.
In the terminal app, `u` opens the Inbox from any page.
