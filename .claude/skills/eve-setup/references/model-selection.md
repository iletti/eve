# Model selection for an eve agent

The model lives in `agent/agent.ts` via `defineAgent({ model })`. There are four
ways to wire it. **Always confirm the path and the model with the user** — do
not pick for them. This is the "model choice is always open" contract.

If `agent/agent.ts` is absent, eve defaults to `anthropic/claude-sonnet-4.6`.
Once `agent.ts` exists, `model` is required.

## Decision tree

```
Does the user already have a provider API key (e.g. ANTHROPIC_API_KEY)
they want to use directly, without Vercel?
├── No, keep it simple ........................ Path A: Gateway id string
├── Yes, and route through Vercel's gateway ... Path D: BYOK through gateway
└── Yes, and call the provider directly ....... Path B: Direct provider model

Want to switch models later from the dev TUI's /model picker?
└── Use a string-literal model (Path A or D). A direct anthropic(...) call
    (Path B) is "external" routing and must be edited in source.
```

When in doubt, recommend **Path A (Vercel AI Gateway)** — it is the eve default,
needs one credential, and exposes the whole catalog. Recommend the latest Claude
model (`anthropic/claude-opus-4.8` for the strongest, `anthropic/claude-sonnet-4.6`
for the balanced default) unless the user prefers another provider.

---

## Path A — Gateway model id string (default, simplest)

A `provider/model` string routes through the
[Vercel AI Gateway](https://vercel.com/docs/ai-gateway). One credential reaches
every model in the [gateway catalog](https://vercel.com/ai-gateway/models).

```ts title="agent/agent.ts"
import { defineAgent } from "eve";

export default defineAgent({
  model: "anthropic/claude-opus-4.8", // any catalog id, e.g. openai/gpt-5.5
});
```

Credential (one of):

- `AI_GATEWAY_API_KEY=...` in `.env.local`, or
- `vercel link` in the project, which provides a `VERCEL_OIDC_TOKEN`.

✅ Rewritable by the dev TUI `/model` command.

---

## Path B — Direct provider model (your own key, no gateway)

Install the provider's AI SDK package and pass a provider-authored
`LanguageModel`. The call goes straight to the provider; the gateway is not
involved.

```bash
npm install @ai-sdk/anthropic   # or @ai-sdk/openai, @ai-sdk/google, ...
```

```ts title="agent/agent.ts"
import { anthropic } from "@ai-sdk/anthropic";
import { defineAgent } from "eve";

export default defineAgent({
  model: anthropic("claude-opus-4.8"),
});
```

Credential: that provider's key, e.g. `ANTHROPIC_API_KEY=...` in `.env.local`.

⚠️ This is **external routing**: the dev TUI `/model` command and the in-TUI
provider config are disabled for it. To change the model, edit `agent.ts`. Tell
the user this when they choose this path.

Provider packages are ordinary project dependencies. A fresh scaffold ships the
core `ai` package but **not** every provider package — install the one you import.

---

## Path C — eve default (no config)

If the user wants the absolute minimum and is fine with the default, you can omit
`agent/agent.ts` entirely; eve uses `anthropic/claude-sonnet-4.6` through the
gateway. Still set a gateway credential (Path A). Prefer writing `agent.ts`
explicitly so the choice is visible and reviewable.

---

## Path D — BYOK (your key, through the gateway)

Use a gateway model id string but supply your own provider key via the gateway
`byok` block. Routing is still through the gateway, but billing/quota use your
key. This is what `eve init --byok`-style scaffolds produce.

```ts title="agent/agent.ts"
import { defineAgent } from "eve";

export default defineAgent({
  model: "anthropic/claude-opus-4.8",
  modelOptions: {
    providerOptions: {
      gateway: {
        byok: {
          anthropic: [{ apiKey: process.env.ANTHROPIC_API_KEY! }],
        },
      },
    },
  },
});
```

Credential: the provider key named in the block, e.g. `ANTHROPIC_API_KEY`. The
env var name is your convention — it is passed explicitly, so it can be renamed.

✅ The `model` is still a string literal, so `/model` can rewrite it.

---

## Env var cheat sheet

| Path | Provider direction | Required env var |
| --- | --- | --- |
| A — Gateway id | Vercel AI Gateway | `AI_GATEWAY_API_KEY` *or* `VERCEL_OIDC_TOKEN` (via `vercel link`) |
| B — Direct | Provider directly | provider key, e.g. `ANTHROPIC_API_KEY` |
| D — BYOK | Gateway, your key | the key named in the `byok` block |

Put credentials in `.env.local` (the scaffold gitignores `.env*`). Never paste a
real key for the user — instruct them to add their own, and report which env var
you wired.

## Provider terms

Model use is subject to the terms, data-processing commitments, and retention
behavior of the selected provider and routing path. Before using real customer
data, confirm the chosen provider/path is appropriate for it. See the gateway
catalog and the provider's own terms.

## Switching models later

- **String-literal models (A, C, D):** run `eve dev` and use `/model` for a
  searchable catalog picker that rewrites `agent.ts` and hot-reloads. `/model`
  also configures the provider credential (link a project or paste a key).
- **Direct provider models (B):** edit `agent.ts` by hand.
</content>
