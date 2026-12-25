# Agent Skills

My [Agent Skills](https://agentskills.io/home) and community bookmarks.

## Installation

Run from your project directory with Node.js 22.20+.

```bash
npx skills add zhangwanli09/skills
```

[More installation options](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)

## Skills I Maintain

- [dev-schedule](./skills/dev-schedule/SKILL.md) builds an Excel schedule from requirements and code, with tasks and hour estimates.
- [monthly-work-summary](./skills/monthly-work-summary/SKILL.md) drafts a monthly report from Git commits. Run `/monthly-work-summary` where supported.
- [codex-third-party-model](./skills/codex-third-party-model/SKILL.md) configures third-party or self-hosted providers in named Codex CLI profiles.
- [agent-config-sync](./skills/agent-config-sync/SKILL.md) audits and syncs project instructions, skills, and MCP settings across coding agents.

<details>
<summary>Community Skills</summary>

Related CLI commands appear in parentheses after each skill. You can run commands starting with `npx` without installing the CLI globally.

| Repository | Skills |
| --- | --- |
| addyosmani/agent-skills | [code-simplification](https://github.com/addyosmani/agent-skills/blob/HEAD/skills/code-simplification/SKILL.md) |
| anthropics/skills | [algorithmic-art](https://github.com/anthropics/skills/blob/HEAD/skills/algorithmic-art/SKILL.md), [canvas-design](https://github.com/anthropics/skills/blob/HEAD/skills/canvas-design/SKILL.md), [frontend-design](https://github.com/anthropics/skills/blob/HEAD/skills/frontend-design/SKILL.md), [mcp-builder](https://github.com/anthropics/skills/blob/HEAD/skills/mcp-builder/SKILL.md) ([`npx @modelcontextprotocol/inspector`](https://github.com/modelcontextprotocol/inspector) for testing, [`npx @modelcontextprotocol/codemod@latest`](https://github.com/modelcontextprotocol/typescript-sdk/tree/main/packages/codemod) for TypeScript SDK migration), [skill-creator](https://github.com/anthropics/skills/blob/HEAD/skills/skill-creator/SKILL.md) ([`claude -p`](https://code.claude.com/docs/en/cli-reference) for description optimization) |
| ChromeDevTools/chrome-devtools-mcp | [chrome-devtools-cli](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/HEAD/skills/chrome-devtools-cli/SKILL.md) ([`chrome-devtools`](https://github.com/ChromeDevTools/chrome-devtools-mcp#cli)) |
| docker/skills | [docker-build-strategies](https://github.com/docker/skills/blob/HEAD/skills/docker-build-strategies/SKILL.md) ([`docker buildx`](https://docs.docker.com/reference/cli/docker/buildx/)), [docker-compose-patterns](https://github.com/docker/skills/blob/HEAD/skills/docker-compose-patterns/SKILL.md) ([`docker compose`](https://docs.docker.com/reference/cli/docker/compose/)), [docker-destructive-guardrails](https://github.com/docker/skills/blob/HEAD/skills/docker-destructive-guardrails/SKILL.md) ([`docker`](https://docs.docker.com/reference/cli/docker/)), [docker-docs](https://github.com/docker/skills/blob/HEAD/skills/docker-docs/SKILL.md), [docker-project-foundations](https://github.com/docker/skills/blob/HEAD/skills/docker-project-foundations/SKILL.md) ([`docker`](https://docs.docker.com/reference/cli/docker/), [`docker compose`](https://docs.docker.com/reference/cli/docker/compose/)) |
| GoogleChrome/modern-web-guidance | [modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance/blob/HEAD/skills/modern-web-guidance/SKILL.md) ([`npx modern-web-guidance@latest`](https://github.com/GoogleChrome/modern-web-guidance)) |
| mattpocock/skills | [codebase-design](https://github.com/mattpocock/skills/blob/HEAD/skills/engineering/codebase-design/SKILL.md), [domain-modeling](https://github.com/mattpocock/skills/blob/HEAD/skills/engineering/domain-modeling/SKILL.md), [grill-with-docs](https://github.com/mattpocock/skills/blob/HEAD/skills/engineering/grill-with-docs/SKILL.md), [grilling](https://github.com/mattpocock/skills/blob/HEAD/skills/productivity/grilling/SKILL.md), [improve-codebase-architecture](https://github.com/mattpocock/skills/blob/HEAD/skills/engineering/improve-codebase-architecture/SKILL.md), [tdd](https://github.com/mattpocock/skills/blob/HEAD/skills/engineering/tdd/SKILL.md), [writing-for-agents](https://github.com/mattpocock/skills/blob/HEAD/skills/productivity/writing-for-agents/SKILL.md) |
| microsoft/playwright-cli | [playwright-cli](https://github.com/microsoft/playwright-cli/blob/HEAD/skills/playwright-cli/SKILL.md) ([`npx playwright cli`](https://github.com/microsoft/playwright-cli#local-installation) with local Playwright 1.59+) |
| modelcontextprotocol/ext-apps | [add-app-to-server](https://github.com/modelcontextprotocol/ext-apps/blob/HEAD/plugins/mcp-apps/skills/add-app-to-server/SKILL.md), [create-mcp-app](https://github.com/modelcontextprotocol/ext-apps/blob/HEAD/plugins/mcp-apps/skills/create-mcp-app/SKILL.md) |
| shadcn-ui/ui | [shadcn](https://github.com/shadcn-ui/ui/blob/HEAD/skills/shadcn/SKILL.md) ([`npx shadcn@latest`](https://ui.shadcn.com/docs/cli)) |
| upstash/context7 | [find-docs](https://github.com/upstash/context7/blob/HEAD/skills/find-docs/SKILL.md) ([`npx ctx7@latest`](https://context7.com/docs/clients/cli)) |
| vercel-labs/agent-browser | [agent-browser](https://github.com/vercel-labs/agent-browser/blob/HEAD/skills/agent-browser/SKILL.md) ([`npx agent-browser`](https://github.com/vercel-labs/agent-browser)) |
| vercel-labs/agent-skills | [vercel-composition-patterns](https://github.com/vercel-labs/agent-skills/blob/HEAD/skills/composition-patterns/SKILL.md), [vercel-react-best-practices](https://github.com/vercel-labs/agent-skills/blob/HEAD/skills/react-best-practices/SKILL.md), [vercel-react-view-transitions](https://github.com/vercel-labs/agent-skills/blob/HEAD/skills/react-view-transitions/SKILL.md), [web-design-guidelines](https://github.com/vercel-labs/agent-skills/blob/HEAD/skills/web-design-guidelines/SKILL.md) |
| vercel-labs/skills | [find-skills](https://github.com/vercel-labs/skills/blob/HEAD/skills/find-skills/SKILL.md) ([`npx skills`](https://github.com/vercel-labs/skills)) |
| vercel/ai | [ai-sdk](https://github.com/vercel/ai/blob/HEAD/skills/ai-sdk/SKILL.md) |

</details>

[MIT License](./LICENSE)
