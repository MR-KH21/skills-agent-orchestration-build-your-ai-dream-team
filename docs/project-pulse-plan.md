# Project Pulse implementation plan

## Goal

Build Mona's lightweight, polished static dashboard so contributors can quickly see active projects, owners, status, recent activity, priority or risk, and a short summary. Use the requirements in `.github/project-pulse-brief.md`. Keep the app dependency-light and load project records from `app/project-data.json`.

## File assignments

| File | Owner | Responsibilities |
| --- | --- | --- |
| `app/index.html` | Coder | Create the semantic page structure with the exact title `Project Pulse`; link `styles.css`; load `project-data.json` and render a visible `.project-card` for each project. Show name, owner, status, recent activity, priority, and a short contributor-friendly summary. Include appropriate loading and data-load error states. |
| `app/styles.css` | Designer | Create the polished, responsive dashboard visual design. Include `.dashboard` and `.project-card` selectors, clear status and priority treatments, readable spacing and typography, rounded card corners, shadows, accessible contrast, and visible keyboard focus. Keep selectors aligned with the agreed HTML hooks. |
| `app/project-data.json` | Coder | Provide representative dashboard records in a top-level `projects` array. Every project must have `name`, `owner`, `status`, `recentActivity`, and `priority`; include the short summary shown in the UI. Use consistent values that the page can render predictably. |
| `.vscode/launch.json` | Coder | Add strict JSON configuration named `Run Project Pulse Dashboard`. Run `python3 -m http.server 5500` with `cwd` set to `${workspaceFolder}/app`; use `serverReadyAction` to open `http://localhost:%s/index.html`, not the directory root. |

## Agent responsibilities

- **Planner** researches the brief and repository conventions, defines the data and markup contract, assigns file ownership, and records the dependencies and validation below.
- **Orchestrator** coordinates the sequence, communicates the shared contract to both specialists, keeps file scopes separate, integrates their work, and reports any blockers.
- **Designer** owns visual and accessibility decisions and implements only `app/styles.css`. Coordinate the required HTML class hooks with Coder before parallel implementation.
- **Coder** owns `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`. Implement deterministic rendering and clear load failures, keep the page hooks compatible with Designer's CSS, and validate the app and launch configuration.

## Dependencies and phases

1. **Agree on the contract.** Orchestrator confirms the JSON schema and the HTML/CSS hooks before implementation: top-level `projects`; required project fields; `.dashboard`, `.project-card`, and any status/priority hooks used by both files. This is a prerequisite for parallel work.
2. **Implement in parallel.** Designer builds `app/styles.css`; Coder builds the HTML, JSON data, and launch configuration in their assigned files. Once the contract is fixed, these scopes are independent. Coder's page and data share a schema dependency, so Coder must keep field names and rendering consistent.
3. **Integrate sequentially.** Orchestrator checks that the generated markup uses Designer's CSS hooks, the data contains every rendered field, and the launch configuration serves the app directory. Resolve any mismatches with the owning agent; do not have both agents edit the same file.
4. **Validate the integrated dashboard.** Run it through `Run Project Pulse Dashboard`, verify the browser opens `index.html` and renders the app, then review the responsive and accessible experience.

## Parallel work decisions

Designer and Coder can work simultaneously after the Orchestrator publishes the shared markup/data contract. Designer's CSS and Coder's HTML, data, and launch configuration have disjoint ownership. Do not start CSS implementation before agreeing on the selectors, or integration will require avoidable rework. Integration and launch verification must happen after both parallel tasks finish.

## Validation expectations

- Parse `app/project-data.json` and `.vscode/launch.json` as JSON; ensure launch JSON has no comments.
- Confirm each data record has `name`, `owner`, `status`, `recentActivity`, and `priority`, and the page renders those values and the summary in project cards.
- Check that `index.html` has the exact `Project Pulse` title, references `styles.css` and `project-data.json`, and renders cards with the `project-card` class. Confirm the CSS includes `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`.
- Confirm the launch configuration has the required name, serves from `app/` using the assigned Python command and working directory, and opens `/index.html` rather than a directory listing.
- Start the configured launch target and verify the browser displays project cards. Check that empty or failed data loading produces a clear user-facing state rather than a blank page.
- Review the dashboard at narrow and wide viewport sizes. Check semantic structure, keyboard focus visibility, readable contrast, and that status and priority are understandable without relying on color alone.

## Assumptions and open questions

- The brief does not supply live project records or a required browser support matrix; use clearly representative sample records and standard modern browser features unless Mona provides data or compatibility requirements.
- A static HTTP server is required because the page loads JSON with a web request; opening `index.html` directly as a local file is not the expected run path.
