# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**NextChat** is a Next.js 14 web application (and optional Tauri desktop app) that provides a chat UI supporting 13+ LLM providers: OpenAI, Anthropic Claude, Google Gemini, DeepSeek, Baidu Ernie, ByteDance Doubao, Alibaba Qwen, Tencent Hunyuan, Moonshot, Iflytek Spark, XAI, ChatGLM, and SiliconFlow.

## Commands

```bash
# Development
yarn dev            # Start dev server with mask file watcher
yarn test           # Jest in watch mode
yarn test:ci        # Jest single-run (CI)
yarn lint           # ESLint

# Production builds
yarn build          # Standalone Next.js build (default for server deploy)
yarn export         # Static export build (for desktop app / CDN)

# Desktop app (Tauri)
yarn app:dev        # Dev with Tauri
yarn app:build      # Build Tauri desktop app

# Utilities
yarn mask           # Compile mask (prompt template) files
yarn prompts        # Fetch community prompt templates from remote
```

Run a single test file:
```bash
node --no-warnings --experimental-vm-modules $(yarn bin jest) test/vision-model-checker.test.ts
```

## Architecture

### Request Flow

```
React component → Zustand store action → ClientApi → LLMApi implementation → Next.js API route (edge) → LLM provider
```

1. **UI** (`app/components/`) — React components. `chat.tsx` is the main chat interface.
2. **State** (`app/store/`) — Zustand stores persisted to `localStorage`/IndexedDB. Exported from `app/store/index.ts`.
3. **Client layer** (`app/client/`) — `ClientApi` in `api.ts` wraps a provider-specific `LLMApi` subclass selected by `ModelProvider` enum. Each provider lives in `app/client/platforms/[provider].ts`.
4. **API routes** (`app/api/`) — Next.js edge-runtime handlers. Most providers have a standalone file (e.g., `anthropic.ts`); there is also a generic `[provider]/` dynamic route.
5. **Config** — Server-side config is read from env vars in `app/config/server.ts`; client-side config is injected via a `<meta>` DOM element (`RUNTIME_CONFIG_DOM`) and read from `app/config/client.ts`.

### Adding a New LLM Provider

Follow the pattern established by existing providers:
1. Add the provider to `ModelProvider` and `ServiceProvider` enums in `app/constant.ts`.
2. Create `app/client/platforms/[provider].ts` extending `LLMApi`.
3. Add a case in `ClientApi` constructor (`app/client/api.ts`) and `getClientApi()`.
4. Create `app/api/[provider].ts` (edge runtime handler).
5. Add the `ApiPath` entry in `app/constant.ts` and rewrite rule in `next.config.mjs` if proxying is needed.
6. Add env var declarations in `app/config/server.ts` and `.env.template`.

### State Management

All global state uses **Zustand**. Store keys (used for localStorage persistence) are defined as the `StoreKey` enum in `app/constant.ts`. The main stores are:

| Store | File | Purpose |
|---|---|---|
| `useChatStore` | `store/chat.ts` | Sessions, messages, active session |
| `useAppConfig` | `store/config.ts` | UI preferences, model defaults |
| `useAccessStore` | `store/access.ts` | API keys, access codes, provider URLs |
| `useMaskStore` | `store/mask.ts` | Prompt templates |
| `usePromptStore` | `store/prompt.ts` | User custom prompts |

### Routing

Routes are defined in the `Path` enum in `app/constant.ts`. The app uses **React Router** inside the Next.js app shell — `app/page.tsx` renders the router and `app/components/home.tsx` maps paths to page components.

### Masks (Prompt Templates)

Masks are TypeScript source files in `app/masks/`. The `yarn mask` command runs `app/masks/build.ts` to compile them. When adding or editing masks, run `yarn mask` or use `yarn dev` which watches and recompiles automatically.

### Build Modes

Controlled by the `BUILD_MODE` env var:
- `standalone` (default) — server-side Next.js with code splitting, used for Vercel/Docker.
- `export` — fully static, single JS chunk, used for the Tauri desktop app.

### MCP Integration

MCP (Model Context Protocol) support is in `app/mcp/`. Enable with `ENABLE_MCP=true`. Server actions are in `app/mcp/actions.ts`; the client wrapper is `app/mcp/client.ts`.

## Key Files

| File | Role |
|---|---|
| `app/constant.ts` | All enums: `Path`, `ApiPath`, `ModelProvider`, `ServiceProvider`, `StoreKey`, base URLs |
| `app/client/api.ts` | `LLMApi` abstract class, `ClientApi` factory, `getHeaders()`, `getClientApi()` |
| `app/store/chat.ts` | Core chat state — sessions, messages, streaming |
| `app/config/server.ts` | All server-side env var declarations and defaults |
| `next.config.mjs` | Webpack config, build mode, CORS headers, provider proxy rewrites |

## Environment Variables

Copy `.env.template` to `.env.local` for local development. Key variables:

- `OPENAI_API_KEY` — required for OpenAI/default provider
- `CODE` — comma-separated access passwords (optional)
- `ENABLE_MCP` — set to `"true"` to enable MCP
- `BUILD_MODE` — `standalone` or `export`
- `DEFAULT_MODEL` — override the default model
- `CUSTOM_MODELS` — `+model-name` to add, `-model-name` to hide, `name=display` to rename; comma-separated

Each provider has its own `*_API_KEY`, `*_URL` env vars declared in `app/config/server.ts`.
