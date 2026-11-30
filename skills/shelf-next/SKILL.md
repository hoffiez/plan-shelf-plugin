---
name: shelf-next
description: "Take the next unfinished step of the user's Plan Shelf plan and do it: mark it in progress, do the work, check it off. Run only when the user runs /shelf-next or $shelf-next."
argument-hint: "[step number, optional]"
disable-model-invocation: true
---

# Do the next step

Do the next step of the user's plan on Plan Shelf, from start to finish.

Plan Shelf is a checklist app on the user's Mac. Its MCP tools (`get_plan`, `propose_steps`, `describe_step`, `start_step`, `complete_step`, `leave_note`) are how you read and change it. If they aren't available, say that Plan Shelf isn't connected to this agent (Plan Shelf → Settings → Agents) and stop.

Talk to the user, and write tasks and descriptions, in the language the user uses in this conversation. When a tool takes a plan's title, pass the "Plan:" line from `get_plan`.

1. **Pick.** Call `get_plan`. If the user gave a step number or text with this command, take that step. Otherwise take the step marked current, or the first one not done. Nothing left: say the plan is done and stop.
2. **Read it.** The step's description and attached files are its spec: read them before working.
3. **Start.** Call `start_step` with the step and the plan's title. Say in one line which step you're doing.
4. **Do the work.** All of it, the way the description asks. If you hit a decision that is the user's to make, ask and stop there: the step stays in progress.
5. **Check it.** Verify the result the way the step says (or the obvious way: run it, test it, look at it). Don't check off what you haven't verified.
6. **Finish.** Call `complete_step` with the step, the plan's title, and a short note: what's done and anything the user must check. Then name the next step and ask whether to go on. Don't start it on your own.