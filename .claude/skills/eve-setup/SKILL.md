---
name: eve-setup
description: Add the eve agent framework to any project — fresh or brownfield — and configure the model. Use when the user wants to install eve, scaffold an eve agent, add eve to an existing repo, or choose/change the model and provider credentials for an eve agent.
---

# eve-setup

Install [eve](https://github.com/vercel/eve) into a project and get a running
agent. eve is a filesystem-first framework for durable backend AI agents: an
agent is a directory (`agent/`) of instructions, tools, skills, channels, and
schedules that eve compiles and runs.

**Model choice is never hardcoded silently.** Picking the model and its
credential is a deliberate step you walk the user through — see
[Step 3](#step-3-choose-the-model-always-ask) and
[`references/model-selection.md`](references/model-selection.md).

## Before you start

- **Node 24+** is required. Check with `node -v`; if older, stop and tell the user.
- **Docs are bundled.** Once `eve` is installed, the full, version-matched docs
  live at `node_modules/eve/docs/` (start at `README.md`). Read the relevant
  guide there before writing eve code — it is the source of truth, not this skill.
- **Do not commit or push** unless the user explicitly asks.

## Step 1 — Decide fresh vs. brownfield

Look at the working directory:

- **No `package.json`, or the user wants a standalone agent** → fresh project.
- **Existing `package.json` and no `agent/` directory** → brownfield (add to existing).
- **`agent/agent.ts` already exists** → eve is already set up. Skip to
  [Step 3](#step-3-choose-the-model-always-ask) to review/adjust the model, or
  help with whatever the user actually wants.

## Step 2 — Install

Prefer the **manual path** when you (a coding agent) are driving, because
`eve init` starts an interactive TUI and holds the terminal. Use `eve init`
only when the user wants the guided experience and can interact with it.

### Fresh project

Manual (recommended for agents):

```bash
mkdir my-agent && cd my-agent
npm init -y
npm pkg set type=module engines.node=24.x
npm install eve@latest ai zod
```

Or interactive (holds the terminal; user stops with Ctrl+C):

```bash
npx eve@latest init my-agent          # add --channel-web-nextjs for Web Chat
```

### Brownfield (existing project)

`eve init .` adds only the `eve`, `ai`, and `zod` dependencies and the `agent/`
files — it does not touch the rest of the project. It also reconciles
`engines.node` to eve's required major (e.g. `24.x`) and warns if it had to
replace an incompatible range.

```bash
npx eve@latest init .                 # interactive
# or, fully by hand:
npm install eve@latest ai zod
npm pkg set engines.node=24.x
```

When adding by hand, also add these scripts if missing:

```bash
npm pkg set scripts.dev="eve dev" scripts.build="eve build" scripts.start="eve start" scripts.typecheck="tsc"
```

## Step 3 — Choose the model (ALWAYS ASK)

Do **not** silently bake in a model. The right model and credential depend on
the user's accounts and data policy, so this is a guided decision.

1. **Read [`references/model-selection.md`](references/model-selection.md)** —
   it has the four ways to wire a model, the env vars each needs, and a decision
   tree.
2. **Ask the user** which path fits (use `AskUserQuestion` with these options):
   - **Vercel AI Gateway** (default, simplest): one credential routes any
     catalog model. Needs `AI_GATEWAY_API_KEY` or `vercel link`.
   - **Direct provider key** (e.g. you already have an `ANTHROPIC_API_KEY`):
     installs `@ai-sdk/<provider>` and calls the model directly, no gateway.
   - **BYOK through the gateway**: your own provider key, but routed via the
     gateway.
3. **Then ask which model**, defaulting to the latest Claude unless they have a
   reason otherwise. The eve default is `anthropic/claude-sonnet-4.6`;
   `anthropic/claude-opus-4.8` is the strongest. Keep the choice theirs.
4. **Write `agent/agent.ts`** for the chosen path (templates in the reference).
5. **Set the credential.** Put the key in `.env.local` (gitignored by the
   scaffold) and tell the user which env var you used. Never invent or paste a
   real key — instruct the user to add their own.

> The `/model` command in `eve dev` lets the user switch models later through a
> searchable catalog **only when `model` is a string literal**. A direct
> `anthropic(...)` call is "external" routing and must be edited in source. Note
> this to the user when they pick the direct-provider path.

## Step 4 — The two required files

Every eve agent needs exactly these to run. `eve init` writes them; on the
manual path, create them yourself.

`agent/instructions.md` — the always-on system prompt:

```md
# Identity

You are a helpful assistant. Use tools when they are available.
```

`agent/agent.ts` — runtime config (model from Step 3). The minimal form:

```ts
import { defineAgent } from "eve";

export default defineAgent({
  model: "anthropic/claude-sonnet-4.6", // replace per Step 3
});
```

`tsconfig.json`, `.gitignore`, and the `#*` import map point at `agent/` —
`eve init` generates these. On a by-hand setup, copy them from
`references/scaffold-files.md` if the project lacks them.

## Step 5 — Add a first tool (optional but recommended)

The filename is the tool name (snake_case). `agent/tools/get_weather.ts`:

```ts
import { defineTool } from "eve/tools";
import { z } from "zod";

export default defineTool({
  description: "Get the current weather for a city.",
  inputSchema: z.object({ city: z.string().min(1) }),
  async execute({ city }) {
    return { city, condition: "Sunny", temperatureF: 72 };
  },
});
```

## Step 6 — Run and verify

```bash
npm run typecheck          # or: npx tsc
npm run dev                # or: npx eve dev  (opens the dev TUI)
```

If `npm run dev` isn't scriptable in your environment, smoke-test the HTTP API
against a running dev server:

```bash
curl -X POST http://127.0.0.1:3000/eve/v1/session \
  -H 'content-type: application/json' \
  -d '{"message":"Say hello."}'
```

A successful response returns a `continuationToken` in the body and an
`x-eve-session-id` header. Stream it with
`GET /eve/v1/session/<id>/stream` (NDJSON).

If the model credential is missing, the dev TUI flags it and `/model` walks the
user through pasting a key or linking a project. Report that to the user rather
than guessing a key.

## Reference

- [`references/model-selection.md`](references/model-selection.md) — the four
  model paths, env vars, and decision tree (read this for Step 3).
- [`references/scaffold-files.md`](references/scaffold-files.md) — the
  supporting files (`tsconfig.json`, `.gitignore`, import map) for by-hand setup.
- `node_modules/eve/docs/` — the complete, version-matched eve documentation.
</content>
</invoke>
