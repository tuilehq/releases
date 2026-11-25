---
name: next
description: Show the next ready tasks in the person's tuile work order and offer to start the first.
disable-model-invocation: true
---

# What's next

Show what the person has said comes next, in their order.

1. Read the person's work order with the tuile `order` tool (`tuile order`): one line a task, across all their projects, top first.
   Group the qualified `repo:ID` entries by their repository prefix without changing their order.
   Resolve only the first ordered task for each distinct prefix with `resolve --json` (`tuile resolve repo:ID --json`), without pinning `--repo` to the launch directory.
   Cache its returned `repo_root` by that prefix and reuse it for every other entry from the repository.
   Run `list --ready --repo <repo_root>` once per resolved repository and cache its ready task IDs.
   Match ready task IDs within their resolved repository, never by an unqualified ID across repositories.
   If an ordered repository cannot be resolved or read, report the gap rather than silently offering later work as next.
   Walk the order and keep the ready ones, in that order.
   Never re-rank, re-sort or reorder tasks, and never suggest a different order unless asked.
2. Show at most five, one line each: ID, title, and a status or claim only if it matters (someone is already on it, or it is waiting on the person).
3. For the first unclaimed one, read its qualified `repo:ID` with the `view` tool and say in one sentence what doing it would involve.
4. Ask whether to start it.
   If the person says yes, claim it first (`work claim ID --repo <repo_root>`, using the resolved root), read its notes and Definition of Done, then begin.

If tuile says this folder has no workspace, say that `/tuile:next` works inside a project tuile manages, and that opening tuile here (or the window's Add project) sets one up.
If nothing is ready, say so and offer `/tuile:capture`.
If the tuile tools are not available, suggest `/tuile:setup`.
