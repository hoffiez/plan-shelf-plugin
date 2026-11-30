---
name: shelf-wrap
description: "Wrap up this session on the user's Plan Shelf: check off steps really finished here, put the leftover work on the shelf, and leave a note to pick up from. Run only when the user runs /shelf-wrap or $shelf-wrap."
disable-model-invocation: true
---

# Wrap up the session

Bring the user's Plan Shelf up to date with what this conversation did, so the next session can start from the shelf alone.

Plan Shelf is a checklist app on the user's Mac. Its MCP tools (`get_plan`, `propose_steps`, `describe_step`, `start_step`, `complete_step`, `leave_note`) are how you read and change it. If they aren't available, say that Plan Shelf isn't connected to this agent (Plan Shelf → Settings → Agents) and stop.

Talk to the user, and write tasks and descriptions, in the language the user uses in this conversation. When a tool takes a plan's title, pass the "Plan:" line from `get_plan`.

1. **Compare.** Call `get_plan`, then go through what this conversation actually did.
2. **Check off** each step that is really finished and verified here: `complete_step` with the step and the plan's title. A step that is only partly done, or done but not checked, stays open: say why in one line in your reply. Never check off a step on a guess.
3. **Update** the description of each unfinished step this chat worked on (`describe_step` with `append: true`): what's done, what's left, and where to pick it up (files, commands, open questions).
4. **Leftovers.** Work this chat found but didn't do (follow-ups, bugs noticed, checks the user should do by hand, decisions they owe) goes on the shelf with `propose_steps`, each with a description. Skip what's already there.
5. **Note.** Finish with a note for the user (`leave_note`, or the note of your last `complete_step`): two or three plain sentences on where things stand and what you need from them, the key point in **bold**.
6. **Reply** with a short list: checked off, left open (and why), added to the shelf.