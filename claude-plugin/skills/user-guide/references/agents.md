---
summary: Ask for work, follow agents while they work, and choose which AI does it.
---

# Agents

An agent works on one task at a time.
It reads the task, claims it so you can see who is on it, and writes its progress back to the task.
Start one from the composer, from a task, or from a terminal.

## Ask for work

Type a request in the composer at the bottom of any page, then send it.
Add what it is about first:

- **Tasks:** type `@` and pick one, or drag a task row onto the composer.
- **Pictures:** paste, drop, or press **Picture**.

| Key | What happens |
|---|---|
| `↵` | Send it. The chat opens in the middle of Home and its agent starts. |
| `⌥↵` | Start it in the background. Follow it on Agents & jobs. |
| `⌘↵` | File it as a task. No agent starts. |
| `⇧↵` | New line. |

The send button shows the key it will answer to, so hold `⌥` or `⌘` to see what happens before you press `↵`.
`⌘↵` takes words only: a request with tasks or pictures attached goes with `↵`.

With no task attached, tuile files one from your first line, named as a short action ("the export button does nothing" becomes **Fix export button**).
With several tasks attached, each gets its own agent.

## Start from a task

Select a task and press `a`.
Its agent opens in a pane beside the list, and one starts if none is running.

## Talk to an agent

The conversation streams replies as they come, with each tool the agent used and its result.

- Type while it works to steer it. `↵` sends at its next step.
- `⌥↵` queues a message for when it is done.
- **Stop** ends the current run. The conversation stays.
- `Esc` puts the conversation away. The agent keeps working.
- **Resolve** ends the agent and closes the conversation for good. Its history stays with the task.

A message the agent has not read yet shows above the composer with **Edit**, **Cancel** and **Send now**.

## When Drift suggests a new chat

Drift warns before sending a message that looks like a new topic.
With a [TypeSafe key configured](settings.md#set-up-drift), it checks your draft when you try to send it in an existing chat.
Without a key, your message sends as usual without a check.

- **Keep editing** leaves the draft unsent and returns you to it.
- **Send here anyway** sends the draft to the current chat.

Drift never opens a new chat or moves your draft.
When you try to send, the check sends short excerpts of the chat's task title and your draft to TypeSafe, even if no warning appears.
It doesn't send pictures, replies, or tool output.

## Follow a chat’s checklist

Select the chat on **Home** or **Agents & jobs**, then open **Detail**.
When Pi shares a checklist, its steps appear in the task progress timeline above **Outputs**.

- A subtask chat shows its steps under that subtask.
- A parent task chat shows its steps alongside the subtasks.
- A chat without subtasks shows its steps on their own.

Reopen the chat to see its latest checklist in **Detail**.
If Pi clears the checklist, its steps remain only in the conversation history.

## See who is working

A working agent shows at the top of the window. Click it to open its conversation.

**Agents & jobs** lists the agent sessions in your workspaces, including Claude Code and Codex sessions you started yourself in a terminal.
Each one, and each run, is in one of seven states:

| State | Meaning |
|---|---|
| Waiting on you | It asked a question and is paused for the answer |
| Failed | Its last reply failed, it stopped moving, or it was cut off partway |
| Ready for review | It finished and left work for you to look at: a pull request, commits or edits |
| Working | In the middle of a turn |
| Not started | It waits for its turn to start |
| Done | It finished and nothing is left to look at, or its work was merged |
| Stopped | It ended or went quiet without finishing; it can be continued |

Where a state has a narrower word, it follows the state: "Waiting on you · Question open", "Done · Merged", "Working · PR queued".

The same page has **Scheduled**, for jobs that run on a timer, and **History**, for past runs.
A task an agent hands back for review also waits in the [Inbox](inbox.md#review-work-an-agent-handed-back).

## Let an agent drive the window

An agent you start from the window can see the page you are on, change the list you are looking at, and open pages for you.
Ask it "show me what is in review" and it filters Tasks.

## Where agents keep files

Each conversation gets a dated folder in `~/.tuile/sessions/`, such as `2026-11-09-fix-safari-export`.
The agent works in its `scratch` folder and moves a file to `deliverables` only after you approve it.
New versions sit beside old ones (`plan.v2.md`) instead of replacing them.

### Reveal a file from a reply

In a desktop chat, click a file link or focus it and press `Enter` to select the file in Finder.
If the file was moved or deleted, open **Files** in that chat to look for its new name or another version.

In a Tuile chat turn with a session folder, run `tuile chat file-link scratch/plan.v2.md` with your file's path.
Paste the printed Markdown into the reply.
The file must already exist in `scratch` or `deliverables`.

## Choose the AI

tuile's agents run on Pi, which works with the provider you already use: Anthropic, OpenAI, Google and others.
You connect one during the first run.

To use Claude Code or Codex instead, set `agent_harness` to `claude`, `codex` or `pi` in `~/.tuile/settings.toml`.
Claude Code and Codex run in a terminal pane rather than a chat.

An idle conversation stops its agent after 30 minutes to free memory, and your next message picks it up where it left off.
Set `agent_idle_stop_minutes` in the same file to change the wait; `0` never stops it.

## Teach your own agent about tuile

If you run Claude Code, Codex or Pi yourself, install tuile's skills so they know how to read and update tasks:

```sh
tuile skill install --agent all
```

This writes skill files to each agent's personal skills folder.
It adds no hooks and stores no credentials.
