# Plan Shelf for Claude Code

[Plan Shelf](https://planshelf.app/r/claude-plugin) is a small checklist on your Mac that holds the plan you work through with an agent, step by step. This plugin connects Claude Code to it.

**It needs the Plan Shelf app** (free, macOS 14 or later). The plugin has no code of its own: it starts the app's MCP server and forwards two hooks to the running app. Without the app, the hooks do nothing and the MCP server reports that Plan Shelf isn't installed.

## What you get

- **Tools for the agent.** Claude reads your plan (`get_plan`), suggests tasks (`propose_steps`), marks a step in progress and done (`start_step`, `complete_step`), writes a step's description (`describe_step`) and leaves a short note on where it stopped (`leave_note`).
- **Progress without asking.** When you send Claude a task from the shelf, the task shows as in progress while Claude works, and waits for you when the turn ends. It's checked off only when Claude says it's done, and you can undo it.
- **Commands.** `/plan-shelf:shelf` puts something on the shelf for later, `/plan-shelf:shelf-plan` breaks a goal into steps, `/plan-shelf:shelf-next` takes the next step, `/plan-shelf:shelf-keep` saves the last result to a step, `/plan-shelf:shelf-wrap` closes the current step.

## Install

1. Install [Plan Shelf](https://planshelf.app/r/claude-plugin) and open it once.
2. In Claude Code:

   ```
   /plugin marketplace add hoffiez/plan-shelf-plugin
   /plugin install plan-shelf@plan-shelf
   ```

3. Start a new Claude Code session.

If you already connected Claude Code from the app (Plan Shelf → Settings → Agents), you don't need this plugin. Use one or the other.

## Privacy

Everything stays on your Mac. The plugin talks only to the Plan Shelf app, over a local socket. It sends nothing to any server.

## License

MIT
