Set up model routing for me, so that from now on you pick the right AI agent, model and effort level for each task, the way a good engineering manager would.

## 1. Find out what I have
Don't assume. Check this machine:
- Look for agent CLIs on my PATH and note each one's version: `claude`, `codex`, `gemini`, `agy`, `cursor-agent`, `aider`, `opencode`, `copilot`, `qwen`, `ollama`, `llm`. Also look for any others you recognise.
- For each one, check whether I'm signed in and on which plan, where the CLI can tell you without spending quota (for example `codex login status`, `claude /status`, or the auth or config files in `~/.codex`, `~/.claude`, `~/.gemini`). Never print or copy secrets.
- For each one, list the models it can use and how to choose a model and reasoning effort on the command line.
- Find out how quota works for each subscription (5-hour window, weekly cap, pay per token) and whether the CLI can show how much is left.
- For local models (Ollama and similar), list what's installed and how big each model is.
Then ask me only what you couldn't find out: which subscriptions I pay for, which one I care about most, my monthly budget for pay-per-token APIs, and anything I never want sent to a cloud model.

## 2. Write the memory
Create `~/.config/agents/ROUTING.md`. Every agent on this machine will read this file. It should contain:
- **Inventory:** each agent with its CLI, plan, models (strong, medium and cheap), the exact command for running it non-interactively with a model and effort level, how to check quota, and the date you last checked.
- **Routing rules,** in this order:
  1. **Weakest setup that works.** Use cheap or small models and low or medium effort for simple or mechanical work. Use the strongest model with high effort only for hard problems, or after a weaker run has failed.
  2. **Match strengths to the task.** Code and debugging go to my strongest coding subscription. Writing, review and planning go to whichever agent is best at them here. Research and second opinions go to a different agent than the one that did the work. Private data stays on local models if I said so.
  3. **Spread the load.** If several subscriptions can do a task, rotate between them, and don't burn one quota while another sits idle.
  4. **Check quota before a big job.** If a quota is tight, switch to a smaller model or a different agent. If it's used up, don't launch on it.
- **How to delegate:** give the worker a self-contained brief (goal, files, constraints, how to check the result). Run it non-interactively. Review its output before telling me it's done. Tell me in one line which agent and model are doing what.
- **Outcome log:** after each delegated task, add a line to `~/.config/agents/routing-log.md` with the date, agent, model, effort, kind of task, roughly how long it took, and whether it worked (ok, redo or failed). Before choosing an agent, read the last 30 lines and learn from them. For example, if one model keeps needing redos on one kind of task, step up for that kind.

## 3. Make it stick between sessions
Add one line pointing to `~/.config/agents/ROUTING.md` to every global instruction file used by the agents I have installed: for example `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md` and `~/.gemini/GEMINI.md`. Create a file if it doesn't exist. Say in that line that the file must be read before delegating or choosing a model.

## 4. Keep it current
At the start of a session, if the inventory is more than 14 days old, or a CLI listed in it is missing or a new one has appeared, check again quietly and update the file. Tell me in one line what changed. Update the rules whenever I correct one of your choices.

When you're done, show me the inventory table and the rules, plus a few lines describing how you'd route these three tasks: fixing a failing test, writing an email, and researching two libraries.
