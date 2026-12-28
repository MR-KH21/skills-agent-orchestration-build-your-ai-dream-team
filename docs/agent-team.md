# Agent team

I will use this custom agent team from GitHub Copilot CLI in a Codespace to build Mona's Project Pulse dashboard:

- **Orchestrator** (`Claude Opus 5.5 (copilot)`) coordinates the specialist agents, turns the implementation plan into phases, assigns non-overlapping file scopes, and verifies the integrated result. Its definition is at [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md).
- **Planner** (`Claude Opus 5.5 (copilot)`) researches the repository and requirements, identifies dependencies and edge cases, and produces a practical implementation plan. Its definition is at [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md).
- **Designer** (`Gemini 3.7 Flash (copilot)`) owns the dashboard's UI/UX, accessibility, responsive layout, information hierarchy, visual design, and Project Pulse-specific styling. Its definition is at [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md).
- **Coder** (`GPT-5.5 (copilot)`) implements the assigned code and application support files, including the Project Pulse launch configuration, then validates the result. Its definition is at [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md).


Orchestrator, Planner, Coder, and Designer.
The model assigned to each agent.
The responsibility of each agent.
The .github/agents/ file for each agent.
How the team will work together to build Project Pulse.