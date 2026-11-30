---
name: shelf-plan
description: "Break a goal into a plan of steps on the user's Plan Shelf, each with a short description, without starting the work. Use when the user runs /shelf-plan or $shelf-plan, or asks to \"plan it out on the shelf\" or \"make a plan of steps\"."
argument-hint: "[goal]"
---

# Plan it out on the shelf

Turn the user's goal into a plan of steps on their Plan Shelf. Plan only: don't start the work.

Plan Shelf is a checklist app on the user's Mac. Its MCP tools (`get_plan`, `propose_steps`, `describe_step`, `start_step`, `complete_step`, `leave_note`) are how you read and change it. If they aren't available, say that Plan Shelf isn't connected to this agent (Plan Shelf → Settings → Agents) and stop.

Talk to the user, and write tasks and descriptions, in the language the user uses in this conversation. When a tool takes a plan's title, pass the "Plan:" line from `get_plan`.

1. **Goal.** The text the user gave with this command, or what this conversation is working toward. If the goal is unclear, ask one short question first.
2. **Look before planning.** Read what you need (code, files, docs) to make the steps real. Keep it short: enough to plan, not to do the work.
3. **Steps.** 3 to 10 steps, in order. Each is a piece of work the user would check off on its own, a short line starting with a verb. Put the detail in each step's description: what to do, where (files, places), what "done" means, and anything the step depends on. A step must make sense to an agent that gets only that step and its description.
4. **Save.** Call `propose_steps` with all steps and their descriptions in one call, and a short `plan` title (the goal in a few words) in case this chat has no plan yet. Give `due` only to steps the user gave a date for.
5. **Reply** with the steps as a numbered list, one line each, and say they're waiting on the shelf for the user to accept. Don't start step 1 unless the user asks.