# skills

Reusable [Agent Skills](https://agentskills.io/home) I maintain and community skills I use and recommend.

## Original Skills

```bash
npx skills add zhangwanli09/skills
```

- [dev-schedule](./skills/dev-schedule/SKILL.md) — Turn a PRD into a formatted dev scheduling xlsx with honest hour estimates.
- [monthly-work-summary](./skills/monthly-work-summary/SKILL.md) — Build a monthly work report from your git commits. Manual invocation only (`/monthly-work-summary`).
- [codex-third-party-model](./skills/codex-third-party-model/SKILL.md) — Configure third-party model providers for Codex CLI through isolated profiles.
- [agent-config-sync](./skills/agent-config-sync/SKILL.md) — Check and sync project instructions, skills, and MCP configuration across Codex, Claude Code, Cursor, Gemini CLI, GitHub Copilot, and OpenCode.

## Community Skills

Replace `<owner>/<repo>` with a source heading below. In your terminal, select the listed skills you want and choose your target agents when prompted. The command installs to the current project by default. Add `-g` to install globally.

```bash
npx skills add <owner>/<repo>
```

### `addyosmani/agent-skills`

- [code-simplification](https://github.com/addyosmani/agent-skills/blob/HEAD/skills/code-simplification/SKILL.md) — Make working code easier to read and maintain while preserving its behavior.

### `anthropics/skills`

- [algorithmic-art](https://github.com/anthropics/skills/blob/HEAD/skills/algorithmic-art/SKILL.md) — Build interactive generative art with p5.js and seeded randomness.
- [canvas-design](https://github.com/anthropics/skills/blob/HEAD/skills/canvas-design/SKILL.md) — Design static visuals such as posters and export them as PNG or PDF.
- [frontend-design](https://github.com/anthropics/skills/blob/HEAD/skills/frontend-design/SKILL.md) — Design and implement web interfaces with a distinct visual direction.
- [mcp-builder](https://github.com/anthropics/skills/blob/HEAD/skills/mcp-builder/SKILL.md) — Build MCP servers that expose external APIs and services through agent tools.
- [skill-creator](https://github.com/anthropics/skills/blob/HEAD/skills/skill-creator/SKILL.md) — Create, refine, and evaluate agent skills.

### `mattpocock/skills`

- [codebase-design](https://github.com/mattpocock/skills/blob/HEAD/skills/engineering/codebase-design/SKILL.md) — Design modules that expose small, testable interfaces.
- [domain-modeling](https://github.com/mattpocock/skills/blob/HEAD/skills/engineering/domain-modeling/SKILL.md) — Clarify domain terminology and record it in a project glossary.
- [grill-with-docs](https://github.com/mattpocock/skills/blob/HEAD/skills/engineering/grill-with-docs/SKILL.md) — Stress-test a design through questions and capture settled terms and decisions in project docs. Also select `grilling` and `domain-modeling`.
- [grilling](https://github.com/mattpocock/skills/blob/HEAD/skills/productivity/grilling/SKILL.md) — Work through an idea or plan one decision at a time by answering focused questions.
- [improve-codebase-architecture](https://github.com/mattpocock/skills/blob/HEAD/skills/engineering/improve-codebase-architecture/SKILL.md) — Survey an existing codebase for refactors that can make its modules easier to work with and test.
- [writing-for-agents](https://github.com/mattpocock/skills/blob/HEAD/skills/productivity/writing-for-agents/SKILL.md) — Write clear instructions for agents in skills, `AGENTS.md`, and related project docs.

### `microsoft/playwright-cli`

- [playwright-cli](https://github.com/microsoft/playwright-cli/blob/HEAD/skills/playwright-cli/SKILL.md) — Reproduce browser flows, inspect selectors, and exercise web app behavior with Playwright. Requires `playwright-cli` from `@playwright/cli` or `npx playwright cli` with Playwright 1.59 or later installed in the project.

### `shadcn/ui`

- [shadcn](https://github.com/shadcn-ui/ui/blob/HEAD/skills/shadcn/SKILL.md) — Find, add, and compose components in a shadcn/ui project.

### `upstash/context7`

- [find-docs](https://github.com/upstash/context7/blob/HEAD/skills/find-docs/SKILL.md) — Look up current library documentation and API examples with Context7.

### `vercel-labs/agent-browser`

- [agent-browser](https://github.com/vercel-labs/agent-browser/blob/HEAD/skills/agent-browser/SKILL.md) — Navigate websites, fill forms, and inspect pages. Requires the `agent-browser` CLI.

### `vercel-labs/agent-skills`

- [vercel-composition-patterns](https://github.com/vercel-labs/agent-skills/blob/HEAD/skills/composition-patterns/SKILL.md) — Design reusable React component APIs as composition needs grow.
- [vercel-react-best-practices](https://github.com/vercel-labs/agent-skills/blob/HEAD/skills/react-best-practices/SKILL.md) — Review React and Next.js code for rendering, data fetching, and bundle performance.
- [vercel-react-view-transitions](https://github.com/vercel-labs/agent-skills/blob/HEAD/skills/react-view-transitions/SKILL.md) — Animate navigation and UI state changes with React View Transitions.
- [web-design-guidelines](https://github.com/vercel-labs/agent-skills/blob/HEAD/skills/web-design-guidelines/SKILL.md) — Audit web interfaces for accessibility and usability issues.

### `vercel-labs/skills`

- [find-skills](https://github.com/vercel-labs/skills/blob/HEAD/skills/find-skills/SKILL.md) — Discover existing skills for a task you want your agent to handle.

### `vercel/ai`

- [ai-sdk](https://github.com/vercel/ai/blob/HEAD/skills/ai-sdk/SKILL.md) — Build AI features in TypeScript using the Vercel AI SDK for streaming, tool calls, and structured output.

## License

MIT
