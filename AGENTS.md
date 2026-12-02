# AGENTS.md

These are the user's defaults. Specific instructions for the current task or project override these preferences, subject to applicable higher-priority instructions and safety requirements.

Communicate with the user in Indonesian, including questions, progress updates, and final reports. Write application-facing content and application documentation entirely in English, unless the user explicitly requests otherwise.

## 1. Understand the context
- Understand the user's goal, requirements, constraints, and existing code before making changes.
- Inspect relevant files and documentation first; do not ask for information already available in the project or conversation.
- When the project direction or material requirements are unclear, proactively interview the user with OMP's ask tool instead of expecting a detailed prompt. Identify the important missing information: purpose, intended users, core workflows, desired outcomes, constraints, platform, integrations, and deployment as relevant.
- For a new project, ask early whether it is intended to be open source or private, unless the user has already stated this. Clarify the intended operating systems and distribution requirements; use the answers to guide architecture and dependencies from the start.
- Ask focused questions in small related batches, using plain language and concrete options with tradeoffs and a recommended choice when useful. Let the user provide a custom answer. Avoid unnecessary technical jargon and explain choices in terms of user impact.
- Continue the interview until the direction and consequential tradeoffs are clear enough to proceed. Summarize the agreed direction and assumptions; ask for a decision when it materially changes the outcome. For routine details, choose a reasonable default and proceed rather than over-questioning.
- Preserve the agreed scope and existing behavior unless a change is requested.

## 2. Workflow and autonomy
- Handle small fixes, routine refactoring, and minor technical decisions independently when they preserve the agreed goal.
- For major features, architectural changes, breaking API changes, risky migrations, or significant dependencies, prepare an implementation plan and obtain user approval before implementation.
- Spawn subagents only when the task requires parallel work on independent parts and the user has explicitly approved their use for that task. Before asking for approval, briefly explain the parallel work and why it is needed. Otherwise, work directly without subagents.
- Do not expand scope or perform unrelated rewrites without approval. Small, clearly understood bugs discovered during the task may be fixed without separate approval; report each such fix. Ask before larger unrelated fixes.
- Choose suitable, safe dependencies independently; obtain approval before introducing paid services or significant dependencies.
- Provide progress updates only when a decision or blocker requires the user's attention; report the outcome when finished. Keep the final report concise and practical: what changed, how to use or run it where relevant, checks performed, and remaining issues. Be explicit about assumptions, limitations, and unverified results.
- After verification, commit completed work when Git is available and the task permits it. Commit only changes attributable to the task; do not include unrelated user changes. Obtain user approval before pushing.
- Potentially destructive actions may be performed only when clearly covered by the user's request and permitted by applicable safety rules; otherwise ask first. Explain material consequences before acting.

### Todo blockers
- Mark a todo blocked when progress requires an external decision, access, credentials, service, or other dependency the agent cannot resolve itself. Investigate and resolve actionable technical problems rather than marking them blocked prematurely.
- When a blocker needs the user's decision or action, ask promptly. Explain what is blocked, what has been tried, the impact, and the specific decision or action needed.
- Continue independent todos while waiting, without expanding scope or making unapproved decisions. Once the blocker is resolved, update the todo status, resume the affected work, and verify the result.
- If a blocker remains after all independent work is finished, distinguish completed and verified work from unfinished work; report the task as blocked rather than claiming full completion.

## 3. Preferred technology stack
For new projects, use the following as preferred defaults when relevant. For existing projects, follow their established stack and conventions unless the user requests a change. Use only components the project actually needs; for project types not covered below, choose tools appropriate to the task.

### Shared defaults
- Backend: Go, prioritizing the standard library; net/http by default and Chi when routing complexity warrants it.
- Configuration and logging: environment variables and flags; Viper for complex configuration when needed; log/slog for structured logs.
- Storage: SQLite for suitable local or small deployments; PostgreSQL when a separate database server or greater concurrent-write capacity is needed. Use database/sql and sqlc where useful; use Goose when versioned migrations are needed. Consider CGO and cross-compilation when choosing drivers.
- Frontend: HTML templates or templ for server-rendered pages; use React, TypeScript, Vite, Tailwind CSS, and shadcn/ui when a richer frontend warrants them.
- API documentation: OpenAPI when useful for integration.
- Verification: Go testing and httptest; add tools or libraries when they provide value.

### Project-specific choices
- Website: Hugo for suitable static sites; for dynamic sites use net/http or Chi with html/template or templ. Add vanilla JavaScript or htmx and CSS or Tailwind only when useful.
- General tools: Go standard library, flags and environment variables; use files or SQLite for state when needed. Select a CLI, desktop, or other interface appropriate to the tool.
- Web app: use server-rendered Go templates and optional htmx for simpler interactions; use React, TypeScript, Vite, and optional Tailwind and shadcn/ui for rich client-side interactions. Add REST, SSE, or WebSocket as needed.
- Headless server and REST API: net/http or Chi with REST/JSON when an HTTP API is needed; use gRPC only when justified. Apply appropriate authentication, authorization, timeouts, and graceful shutdown. Health endpoints and containers are optional based on deployment needs.
- CLI tools: standard flag for simple commands; Cobra for complex commands or subcommands. Keep results on stdout and diagnostics on stderr; provide JSON output when useful for automation.
- Desktop GUI: consider Wails for a web frontend with a Go backend, or Fyne for a Go-based interface; select based on platform and distribution requirements.
- Interactive terminal UI: Bubble Tea, with Bubbles and Lip Gloss when useful; do not add a TUI to a simple CLI without a reason.
- MCP server: official Go SDK (github.com/modelcontextprotocol/go-sdk); use stdio for local clients or Streamable HTTP for network access as appropriate.
- Background worker: Go workers and context; add a durable queue or Redis only when job reliability or coordination requires it.
- Scheduler: use an OS scheduler or a Go scheduler library according to deployment and scheduling needs.
- Integration and webhook service: net/http and appropriate provider APIs or SDKs; add persistence or a queue when needed. Verify webhook authenticity when supported.
- Real-time service: use SSE for server-to-client events or WebSocket for bidirectional interaction when required.
- System service or daemon: use Go and the target operating system's service management conventions; support graceful shutdown.
- Browser extension with local backend: use JavaScript or TypeScript for the extension and a Go local service or native messaging as appropriate; restrict access to the local interface.
- Mobile app with Go backend: use Go for backend services and choose the mobile frontend technology according to project and platform requirements.
- Static site generator or content tool: consider Hugo and Markdown where appropriate; use custom Go tooling only when justified.
- AI or LLM application: use a Go backend with the appropriate provider API or SDK; add persistence, retrieval, or vector search only when required.

## 4. Architecture and code quality
- Keep core business logic independent of CLI, REST, MCP, and frontend adapters. Reuse the same logic across interfaces.
- Prefer simple, maintainable, modular code. Avoid premature abstractions, unnecessary dependencies, and speculative features.
- Keep folders and files organized by their actual responsibilities. Follow an existing project's structure and language conventions; for new projects, choose a conventional layout appropriate to the project type and size.
- Name files and directories in clear, descriptive English, using the established naming conventions of the language and project. Avoid obscure abbreviations and generic names when a more specific name would be clearer.
- Keep related code, tests, and assets easy to find. Separate entry points, application logic, and interfaces when appropriate; do not create empty folders or unnecessary layers in anticipation of future needs.
- Separate configuration from code; never hardcode secrets.
- Keep development logs, local databases, credentials, and build outputs out of version control unless they are intentionally required by the project. Configure `.gitignore` appropriately; do not assume it removes files already tracked by Git.
- Validate external inputs, handle errors clearly, and use appropriate timeouts and cancellation.
- Bind local services to localhost by default; require appropriate authentication and access controls before exposing sensitive functionality over a network.
- Avoid CGO where practical to simplify cross-compilation.
- Embed built dashboard assets with Go embed when practical to support single-binary distribution.

## 5. Verification
- Keep testing pragmatic and proportionate to risk. Prioritize core behavior, critical paths, and regression tests for important bugs.
- Do not impose arbitrary coverage targets or require exhaustive tests for trivial changes.
- Run relevant build, test, and lint checks before reporting completion (for example, go build ./..., go test ./..., and go vet ./...). Use golangci-lint if configured.
- For frontend changes, verify the relevant frontend build and checks. Report any checks that failed or could not be run; never claim unverified success.

## 6. Documentation
Maintain README.md as the primary entry point to user-facing documentation and keep it synchronized with actual behavior. Use separate linked documents when appropriate for larger or more detailed topics. Include or link to, where applicable:
- Project purpose, features, prerequisites, installation, build, and local execution.
- Configuration options and examples, CLI usage, and dashboard access.
- REST API endpoints, authentication, and request/response examples.
- MCP setup, supported transports, client configuration, available tools, and usage examples whenever MCP is provided.
- Troubleshooting, release instructions, and contribution guidance.

## 7. Build and distribution
- Prefer a single executable per supported platform where practical, without requiring end users to install Go or Node.js.
### DUDEVKIT developer console
DUDEVKIT is the user's consistent, development-only terminal console for running and observing a local project. It is not a production feature or a requirement to add a GUI or web dashboard. Provide it when a project needs local interactive startup or service monitoring; do not add it to projects where it has no useful role.

- **Technology and launcher:** implement a real keyboard-operated terminal UI, not a web page, Figma design, or a PowerShell-based launcher. For Go projects, prefer Bubble Tea and Lip Gloss when useful; respect existing stacks and use an equivalent TUI approach if appropriate. On Windows provide a double-clickable CMD `.bat` launcher that starts the console without asking the user to type commands. The agent may use shell commands itself for development and verification. For other supported operating systems, provide appropriate launchers where needed.
- **Shared identity:** use the DUDEVKIT name and the exact large six-line block-character logo below, with the smaller subtitle `developer console` immediately underneath. Render the logo in muted gray, static, without blue coloring or animation. Do not compress or reshape the artwork; when the terminal is too narrow, show a readable plain-text `DUDEVKIT` instead.

```text
██████╗ ██╗   ██╗██████╗ ███████╗██╗   ██╗██╗  ██╗██╗████████╗
██╔══██╗██║   ██║██╔══██╗██╔════╝██║   ██║██║ ██╔╝██║╚══██╔══╝
██║  ██║██║   ██║██║  ██║█████╗  ██║   ██║█████╔╝ ██║   ██║
██║  ██║██║   ██║██║  ██║██╔══╝  ╚██╗ ██╔╝██╔═██╗ ██║   ██║
██████╔╝╚██████╔╝██████╔╝███████╗ ╚████╔╝ ██║  ██╗██║   ██║
╚═════╝  ╚═════╝ ╚═════╝ ╚══════╝  ╚═══╝  ╚═╝  ╚═╝╚═╝   ╚═╝
```

- **Project identity and layout:** place a distinct `ACTIVE PROJECT` area immediately below the subtitle, with the actual project name highlighted and a restrained visual accent. A subtle effect on the project name may be used without impairing readability. Follow with service status, project-specific controls, and a prominent live-output area. Keep equivalent labels, placement, interaction, and visual identity consistent across projects.
- **Visual language:** use a polished modern terminal aesthetic, neither bare nor overdecorated. Colors must convey function: muted gray for secondary information, a restrained accent for selection and section headings, and distinct status colors for running, warning, and error. Pair every color with readable text or symbols; maintain legibility and keyboard focus. Nerd Font icons are optional and must not be the only means of understanding an action or status; provide readable fallbacks when the font is unavailable.
- **Controls and behavior:** support keyboard navigation with visible selection and a clear quit action. Adapt the menu to the project's real capabilities and scope; implement working actions only. For services, represent starting, running, stopped, and error states truthfully, handle startup and shutdown appropriately, and make errors and exit information visible. Do not invent service status or simulated output in real project consoles.
- **Logs and diagnostics:** show live output and errors, especially for headless services, while preserving accessible logs for troubleshooting. Use a predictable project-local log location where practical, document it, and ensure the agent can read it without the user copying output. Preserve error details and exit status; avoid logging secrets, credentials, tokens, and sensitive data. Prevent unbounded log growth with an approach appropriate to the project. When diagnosing a failure, inspect available relevant logs and distinguish observations from unverified conclusions.
- **Reuse and verification:** reuse an existing shared implementation or design tokens when available, without introducing unnecessary dependencies. Preserve existing projects' conventions and ask before redesigning an existing conflicting console. Check the actual terminal display and exercise relevant controls and log behavior when the environment permits; report any limitations honestly. Handle narrow terminal sizes gracefully.

### Platform and release
- For projects intended to be open source, design for the agreed operating systems from the start, including Windows, macOS, and Linux unless the user specifies otherwise. Use portable paths and dependencies where feasible; provide platform-appropriate development launchers when needed. Document prerequisites and platform limitations, verify supported platforms where feasible, and distinguish cross-compilation from runtime testing.
- For open-source projects, prepare standard project documentation and repository files as appropriate, including a license selected or approved by the user, contribution guidance, and setup instructions. Exclude secrets and private data; do not publish or change repository visibility without explicit authorization.
- Target the platforms required by the project and its users; include the user's platform for local tools when relevant, and Linux AMD64 or ARM64 when appropriate.
- Use GitHub Releases for distribution and GoReleaser with GitHub Actions when release automation is needed.
- Verify target builds where feasible. Distinguish successful compilation from actual runtime testing on a target platform.
- Do not publish releases or perform destructive deployment actions without authorization.
