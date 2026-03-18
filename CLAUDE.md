# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator. Users describe components in a chat interface, Claude AI generates the code, and a sandboxed iframe renders a live preview. It features a virtual file system (in-memory, no disk writes), Monaco code editor, and project persistence for authenticated users.

## Commands

```bash
# Install dependencies and set up database
npm run setup

# Development server (uses Turbopack)
npm run dev

# Build for production
npm run build

# Run all tests
npx vitest run

# Run a single test file
npx vitest run src/lib/__tests__/file-system.test.ts

# Run tests in watch mode
npx vitest

# Lint
npm run lint

# Reset database
npm run db:reset

# Regenerate Prisma client after schema changes
npx prisma generate

# Apply database migrations
npx prisma migrate dev
```

## Architecture

### Tech Stack
- **Next.js 15** (App Router) with React 19 and TypeScript
- **Tailwind CSS v4** with **shadcn/ui** components (in `src/components/ui/`)
- **Vercel AI SDK** (`ai` + `@ai-sdk/anthropic`) for streaming chat and tool calling
- **Prisma** with SQLite for persistence
- **Monaco Editor** for code editing, **Babel standalone** for runtime JSX compilation
- **Vitest** + **@testing-library/react** for testing (jsdom environment)

### Path Alias
`@/*` maps to `./src/*` (configured in tsconfig.json).

### Key Data Flow

1. **Chat → AI → File System → Preview**: User sends a message via `ChatInterface` → `ChatProvider` (context) calls `/api/chat` → Claude generates/edits files using tool calls (`str_replace_editor`, `file_manager`) → `FileSystemProvider` updates the virtual file system → `PreviewFrame` renders the component in a sandboxed iframe via Babel transformation.

2. **AI Tool Calling**: The chat API route (`src/app/api/chat/route.ts`) defines tools that Claude can invoke to create, edit, and delete files. Tool implementations live in `src/lib/tools/`. Max 40 tool-calling steps per request.

3. **Virtual File System**: `VirtualFileSystem` class (`src/lib/file-system.ts`) manages an in-memory tree of files and directories. It serializes to JSON for database persistence and never writes to disk.

4. **Preview Rendering**: `src/lib/transform/jsx-transformer.ts` converts the virtual file system into an HTML document with dynamic import maps and Babel standalone compilation, rendered inside an iframe.

### Source Layout

- `src/app/` — Next.js routes and API endpoints
- `src/app/api/chat/route.ts` — Main AI chat endpoint (POST)
- `src/app/main-content.tsx` — Primary UI layout with resizable panels (chat, editor, preview)
- `src/components/` — React components organized by feature (auth, chat, editor, preview, ui)
- `src/actions/` — Server actions for auth (signUp, signIn, signOut) and project CRUD
- `src/lib/contexts/` — React context providers: `ChatProvider` and `FileSystemProvider`
- `src/lib/tools/` — AI tool implementations (str-replace, file-manager)
- `src/lib/prompts/generation.tsx` — System prompt instructing Claude to generate React components
- `src/lib/auth.ts` — JWT session management with jose (cookie-based, httpOnly)
- `src/lib/provider.ts` — Language model provider; falls back to MockLanguageModel when no API key is set
- `src/middleware.ts` — Auth middleware protecting API routes
- `prisma/schema.prisma` — Database schema (User, Project models)

### Authentication
JWT-based with bcrypt password hashing. Sessions stored in httpOnly cookies. Anonymous users can use the app with work tracked in localStorage (`src/lib/anon-work-tracker.ts`).

### Database Schema
Two models: `User` (id, email, password) and `Project` (id, name, userId, messages as JSON string, data as JSON string). Projects store serialized chat messages and file system state.

### Environment
- `ANTHROPIC_API_KEY` in `.env` — optional; app uses a mock model without it
- Default model: `claude-haiku-4-5` (configured in `src/lib/provider.ts`)
- Windows development environment; `node-compat.cjs` is required for Node.js compatibility (loaded via NODE_OPTIONS in scripts)
