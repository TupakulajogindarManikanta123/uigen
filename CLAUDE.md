# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup (install deps + generate Prisma client + run migrations)
npm run setup

# Development server (Turbopack)
npm run dev

# Build
npm run build

# Lint
npm run lint

# Run all tests
npm test

# Run a single test file
npm test -- src/lib/__tests__/file-system.test.ts

# Reset database
npm run db:reset
```

The app runs at http://localhost:3000. Tests use Vitest with jsdom.

## Environment

Copy `.env` and set `ANTHROPIC_API_KEY`. Without a key, the app uses `MockLanguageModel` in `src/lib/provider.ts`, which returns hardcoded static components instead of calling Claude. The real model used is `claude-haiku-4-5`.

Prisma client is generated to `src/generated/prisma` (not the standard location).

## Architecture

### Core Concept

UIGen lets users describe React components in a chat. An AI generates/edits code via tool calls, which is compiled client-side and displayed in a live iframe preview. No generated files are written to disk — everything lives in an in-memory virtual file system.

### Virtual File System (`src/lib/file-system.ts`)

`VirtualFileSystem` is an in-memory tree of `FileNode` objects. It has two roles:

1. **Server-side**: Reconstructed from serialized JSON on each `POST /api/chat` request. The AI tools (`str_replace_editor`, `file_manager`) mutate it during streaming. On finish, the final state is serialized back to the `Project.data` column.

2. **Client-side**: Held in `FileSystemContext`. The `handleToolCall` callback mirrors the same mutations that the server applies, keeping the client in sync during streaming.

### AI Tool Flow (`src/app/api/chat/route.ts`)

- Uses Vercel AI SDK's `streamText` with `maxSteps: 40` for multi-turn tool use.
- Two tools: `str_replace_editor` (create/view/str_replace/insert file operations) and `file_manager` (rename/delete/list).
- Tool definitions live in `src/lib/tools/str-replace.ts` and `src/lib/tools/file-manager.ts`; they close over the server-side `VirtualFileSystem` instance.
- The system prompt is in `src/lib/prompts/generation.tsx` with Anthropic prompt caching enabled.

### Live Preview (`src/components/preview/PreviewFrame.tsx`)

The preview is an `<iframe>` with a generated HTML document. `src/lib/transform/jsx-transformer.ts` handles:
- Transpiling JSX/TSX to JS using `@babel/standalone` in the browser
- Creating blob URLs for each transformed file
- Building an ES module import map (local files as blob URLs, third-party packages routed to `esm.sh`)
- Injecting Tailwind CSS via CDN script tag
- Displaying syntax errors inline if Babel transform fails

### State Management

Two React contexts wrap the main editor UI:
- `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`): owns the `VirtualFileSystem` instance, file selection, and `handleToolCall`
- `ChatContext` (`src/lib/contexts/chat-context.tsx`): wraps `useChat` from `@ai-sdk/react`, passes serialized VFS on each request body, wires `onToolCall` to `FileSystemContext.handleToolCall`

### Auth & Persistence (`src/lib/auth.ts`, `prisma/schema.prisma`)

- JWT sessions via `jose`, passwords hashed with `bcrypt`
- SQLite via Prisma; two models: `User` and `Project`
- `Project.messages` and `Project.data` store JSON strings (chat history and VFS snapshot)
- Anonymous users can work without logging in; anonymous work is tracked in `src/lib/anon-work-tracker.ts` and can be saved if they later sign up
- Server actions in `src/actions/` handle project CRUD
