# Agent Skills

My personal collection of [Agent Skills](https://agentskills.io/home) for development planning, monthly reporting, and coding agent setup, along with community skills I’ve bookmarked.

## Quick Start

Run this from your project directory with Node.js 22.20 or later.

```bash
npx skills add zhangwanli09/skills
```

Use `--skill` to select one skill by name.

```bash
npx skills add zhangwanli09/skills --skill codex-third-party-model
```

Installation defaults to the current project. Add `-g` to make skills available across your projects. For more options, see the [Skills CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add).

## Skills I Maintain

| Skill | What it does |
| --- | --- |
| [dev-schedule](./skills/dev-schedule/SKILL.md) | Turn product requirements into a formatted Excel schedule with tasks and hour estimates based on the project’s code. |
| [monthly-work-summary](./skills/monthly-work-summary/SKILL.md) | Turn your Git commits into a monthly report with project highlights and a self-assessment. Invoke manually with `/monthly-work-summary` where supported. |
| [codex-third-party-model](./skills/codex-third-party-model/SKILL.md) | Set up third-party or self-hosted model providers in Codex CLI using isolated named profiles. |
| [agent-config-sync](./skills/agent-config-sync/SKILL.md) | Audit and sync project instructions, skills, and MCP configuration across Codex, Claude Code, Cursor, Gemini CLI, GitHub Copilot, and OpenCode. |

## Curated Community Skills

Install a community skill from its upstream repository with `npx skills add <owner>/<repo> --skill <name>`.

| Repository | Skills |
| --- | --- |
| addyosmani/agent-skills | [code-simplification](https://github.com/addyosmani/agent-skills/blob/HEAD/skills/code-simplification/SKILL.md) |
| anthropics/skills | [algorithmic-art](https://github.com/anthropics/skills/blob/HEAD/skills/algorithmic-art/SKILL.md), [canvas-design](https://github.com/anthropics/skills/blob/HEAD/skills/canvas-design/SKILL.md), [frontend-design](https://github.com/anthropics/skills/blob/HEAD/skills/frontend-design/SKILL.md), [mcp-builder](https://github.com/anthropics/skills/blob/HEAD/skills/mcp-builder/SKILL.md), [skill-creator](https://github.com/anthropics/skills/blob/HEAD/skills/skill-creator/SKILL.md) |
| mattpocock/skills | [codebase-design](https://github.com/mattpocock/skills/blob/HEAD/skills/engineering/codebase-design/SKILL.md), [domain-modeling](https://github.com/mattpocock/skills/blob/HEAD/skills/engineering/domain-modeling/SKILL.md), [grill-with-docs](https://github.com/mattpocock/skills/blob/HEAD/skills/engineering/grill-with-docs/SKILL.md), [grilling](https://github.com/mattpocock/skills/blob/HEAD/skills/productivity/grilling/SKILL.md), [improve-codebase-architecture](https://github.com/mattpocock/skills/blob/HEAD/skills/engineering/improve-codebase-architecture/SKILL.md), [writing-for-agents](https://github.com/mattpocock/skills/blob/HEAD/skills/productivity/writing-for-agents/SKILL.md) |
| microsoft/playwright-cli | [playwright-cli](https://github.com/microsoft/playwright-cli/blob/HEAD/skills/playwright-cli/SKILL.md) |
| shadcn-ui/ui | [shadcn](https://github.com/shadcn-ui/ui/blob/HEAD/skills/shadcn/SKILL.md) |
| upstash/context7 | [find-docs](https://github.com/upstash/context7/blob/HEAD/skills/find-docs/SKILL.md) |
| vercel-labs/agent-browser | [agent-browser](https://github.com/vercel-labs/agent-browser/blob/HEAD/skills/agent-browser/SKILL.md) |
| vercel-labs/agent-skills | [vercel-composition-patterns](https://github.com/vercel-labs/agent-skills/blob/HEAD/skills/composition-patterns/SKILL.md), [vercel-react-best-practices](https://github.com/vercel-labs/agent-skills/blob/HEAD/skills/react-best-practices/SKILL.md), [vercel-react-view-transitions](https://github.com/vercel-labs/agent-skills/blob/HEAD/skills/react-view-transitions/SKILL.md), [web-design-guidelines](https://github.com/vercel-labs/agent-skills/blob/HEAD/skills/web-design-guidelines/SKILL.md) |
| vercel-labs/skills | [find-skills](https://github.com/vercel-labs/skills/blob/HEAD/skills/find-skills/SKILL.md) |
| vercel/ai | [ai-sdk](https://github.com/vercel/ai/blob/HEAD/skills/ai-sdk/SKILL.md) |

## License

This repository is licensed under the [MIT License](./LICENSE).
