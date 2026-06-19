# Supporting scaffold files (by-hand setup)

`eve init` writes these automatically. When wiring eve into a project by hand
and the project lacks them, create them. Skip any the host project already owns
— in a brownfield repo, do **not** overwrite an existing `tsconfig.json` or
`.gitignore`; merge the relevant bits instead.

## `package.json` essentials

```jsonc
{
  "type": "module",
  "imports": {
    "#*": "./agent/*",
    "#evals/*": "./evals/*"
  },
  "scripts": {
    "build": "eve build",
    "dev": "eve dev",
    "start": "eve start",
    "typecheck": "tsc"
  },
  "engines": {
    "node": "24.x"
  }
}
```

`type: "module"` and the `#*` import map (which resolves `#tools/...` etc. to
`agent/`) are required. The `engines.node` major must match the installed eve
release (eve pins to its lowest supported major).

## `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "types": ["node"],
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "noEmit": true
  },
  "include": ["agent/**/*.ts", "evals/**/*.ts", ".eve/**/*.d.ts"]
}
```

`.eve/**/*.d.ts` carries the types eve generates at compile time, so include it.

## `.gitignore`

```gitignore
node_modules
.env*
.eve
.workflow-data
.next
.output
.nitro
dist
.DS_Store
*.tsbuildinfo
```

`.env*` keeps model credentials out of git. `.eve` is generated build output.

## Optional: built-in HTTP channel

`eve init` writes `agent/channels/eve.ts` so the agent is reachable over HTTP.
If you scaffolded by hand and want the HTTP API, generate it via `eve init` in a
scratch dir and copy the file, or read `node_modules/eve/docs/channels/` for the
current `defineChannel` shape (it changes pre-1.0, so prefer the bundled docs
over a snippet here).

## Adding platform channels later

From an interactive terminal in the project:

```bash
eve channels add slack      # or discord, etc.
```

This is interactive and may run alongside `eve dev`.
</content>
