---
name: shelf-keep
description: "Save the last result of this conversation (findings, a review, research, a plan, a screenshot) to the user's Plan Shelf: into the current step's description, or as a new task. Use when the user runs /shelf-keep or $shelf-keep, or says \"keep this on the shelf\" or \"save it to the step\"."
argument-hint: "[what to keep, or which step]"
---

# Keep it on the shelf

Save a result from this conversation on the user's Plan Shelf, where they can read it and comment on it.

Plan Shelf is a checklist app on the user's Mac. Its MCP tools (`get_plan`, `propose_steps`, `describe_step`, `start_step`, `complete_step`, `leave_note`) are how you read and change it. If they aren't available, say that Plan Shelf isn't connected to this agent (Plan Shelf → Settings → Agents) and stop.

Talk to the user, and write tasks and descriptions, in the language the user uses in this conversation. When a tool takes a plan's title, pass the "Plan:" line from `get_plan`.

1. **What.** What the user named with this command. If nothing, your last substantial answer: findings, a review, research, a plan, or a spec. Files made along the way (screenshots, logs, reports) go with it.
2. **Where.** Call `get_plan`. If the user named a step, use it. Otherwise, if a step is in progress or current and the result belongs to it, use that step. If no step fits, it becomes a new task.
3. **Write it** as Markdown that reads well on its own: a heading, the main point first, then the detail. Tables and ```mermaid diagrams are drawn on the shelf. Keep facts, file paths and numbers exact; drop chat filler ("as discussed above").
4. **Save.**
   - Into a step: `describe_step` with `append: true`, so the step's current description stays. Replace it only if the user asks, or if what you're saving is the newer version of that same spec. Attach files with `files`.
   - As a new task: `propose_steps` with a short title (e.g. "Review findings: login flow") and the text as its description.
5. **Reply** in one line: where it was saved.