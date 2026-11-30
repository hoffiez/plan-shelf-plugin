---
name: shelf
description: "Put something on the user's Plan Shelf as a task for later, with a due date if they give one, without doing it now. Use when the user runs /shelf or $shelf, or says \"put it on the shelf\", \"save it for later\", \"add a task\", \"remind me to…\"."
argument-hint: "[what to save] [when, optional]"
---

# Put it on the shelf

Save what the user named as a task on their Plan Shelf. Don't start on it.

Plan Shelf is a checklist app on the user's Mac. Its MCP tools (`get_plan`, `propose_steps`, `describe_step`, `start_step`, `complete_step`, `leave_note`) are how you read and change it. If they aren't available, say that Plan Shelf isn't connected to this agent (Plan Shelf → Settings → Agents) and stop.

Talk to the user, and write tasks and descriptions, in the language the user uses in this conversation. When a tool takes a plan's title, pass the "Plan:" line from `get_plan`.

1. **What.** The text the user gave with this command. If there's none, take what the conversation was just about: the last idea, fix or follow-up discussed. If that's unclear, ask in one short line.
2. **When.** If the text says when (a date, a weekday, "tomorrow", "in 2 hours", "by Friday 15:00", "end of the month", in any language), pass it as `due` and cut it from the task's text. Write it as a day ("2026-12-05") or a day and time in the user's local time ("2026-12-05T15:00"), worked out from today's date. A day with no time stays a day: don't invent a time. If it says how often ("every Monday", "daily", "workdays"), pass `repeat` instead ("every day", "every 2 weeks", "workdays", "mon, thu"). No date in the text: no `due`.
3. **The task.** A short line that starts with a verb. Put the detail in its description: what and why, what this chat already found (files, errors, decisions, links), and how to tell it's done, so an agent sent this task later can start without this chat. A small, self-explaining task needs no description.
4. **Save.** Call `propose_steps`. Several separate things: one call with several steps. One topic with sub-points: one step, the sub-points in its description. Skip what `get_plan` shows is already there.
5. **Reply** in one line: what went on the shelf, and when it's due. Then stop: no work on the task.