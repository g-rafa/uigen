# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup (install deps + generate Prisma client + run migrations)
npm run setup

# Development server (uses Turbopack + node-compat shim)
npm run dev

# Build
npm run build

# Lint
npm run lint

# Tests (Vitest + jsdom)
npm test

# Run a single test file
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx

# Reset database
npm run db:reset
```

The dev server requires `NODE_OPTIONS='--require ./node-compat.cjs'` (included in npm scripts) — don't invoke `next dev` directly.

## Architecture

UIGen is an AI-powered React component generator with live preview. Users describe components in a chat; Claude generates and edits files in a virtual filesystem; a sandboxed iframe renders the result in real time.

### Request Flow

1. User submits a chat message → `POST /api/chat` (`src/app/api/chat/route.ts`)
2. The route reconstructs the `VirtualFileSystem` from serialized client state, then calls `streamText` (Vercel AI SDK) with two tools: `str_replace_editor` and `file_manager`
3. The AI uses these tools to create/modify files in the virtual filesystem
4. Tool calls are streamed back to the client via `onToolCall` in `ChatProvider`
5. `FileSystemContext.handleToolCall` applies the mutations to the in-memory VFS
6. `PreviewFrame` detects the `refreshTrigger` change, rebuilds the import map from all files, and updates the `<iframe srcdoc>`

### Key Subsystems

**Virtual File System** (`src/lib/file-system.ts`)
An in-memory tree. No files are ever written to disk. Supports create, read, update, delete, rename, and serialize/deserialize. `serialize()` produces a flat `Record<string, FileNode>` that travels in request bodies and is stored in the `Project.data` DB column (JSON string).

**AI Tools** (`src/lib/tools/`)
- `str_replace_editor` — text editor commands: `view`, `create`, `str_replace`, `insert`
- `file_manager` — file management: `rename`, `delete`

**Preview Pipeline** (`src/lib/transform/jsx-transformer.ts`)
1. `transformJSX` — Babel (standalone) compiles JSX/TSX to plain JS
2. `createImportMap` — walks all files, creates blob URLs per file, resolves third-party packages to `esm.sh`, generates placeholder modules for missing local imports
3. `createPreviewHTML` — builds a full HTML document with an ES module import map, Tailwind CDN, and a React error boundary

**Contexts**
- `FileSystemProvider` / `useFileSystem` (`src/lib/contexts/file-system-context.tsx`) — owns the singleton `VirtualFileSystem` instance and triggers re-renders via a `refreshTrigger` counter
- `ChatProvider` / `useChat` (`src/lib/contexts/chat-context.tsx`) — wraps Vercel AI SDK's `useChat`, wires tool calls to `handleToolCall`, and serializes the VFS into each request body

**Auth** (`src/lib/auth.ts`)
JWT-based, stored in an `httpOnly` cookie (`auth-token`). Uses `jose`. Server-only (`import "server-only"`). Anonymous users can work without signing in; work is tracked in `src/lib/anon-work-tracker.ts` and can be migrated on sign-up.

**Provider** (`src/lib/provider.ts`)
Returns `anthropic("claude-haiku-4-5")` when `ANTHROPIC_API_KEY` is set; falls back to `MockLanguageModel` (a static demo that generates a Counter/Form/Card component without any API calls).

**Database** (`prisma/schema.prisma`)
SQLite via Prisma. Two models: `User` (email + bcrypt password) and `Project` (stores `messages` and `data` as JSON strings). Prisma client is generated to `src/generated/prisma`.

### Project Persistence

Projects are only saved when a user is authenticated. On `onFinish`, the chat route updates `Project.messages` (full message history) and `Project.data` (serialized VFS). Anonymous sessions are ephemeral.

### Environment Variables

| Variable | Required | Purpose |
|---|---|---|
| `ANTHROPIC_API_KEY` | No | Enables real Claude; mock used if absent |
| `JWT_SECRET` | No | Defaults to `development-secret-key` |
