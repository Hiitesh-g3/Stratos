# Stratos

Stratos is an AI-augmented project management platform that connects project planning, Kanban execution, contextual AI, implementation roadmaps, team collaboration, analytics, and GitHub repository intelligence in one workspace.

**Stack:** Next.js 15, React 19, TypeScript, Tailwind CSS, Supabase, Drizzle ORM, PostgreSQL, Qdrant, Redis, BullMQ, LangGraph, and OpenAI-compatible AI providers.

## Features

- **Project workspaces** with descriptions, technology stacks, architectural guidelines, members, and roles.
- **Kanban boards** with drag-and-drop tasks, priorities, story points, tags, assignees, dependencies, and activity events.
- **AI Architect** for converting requirements into structured task plans using a Planner, Critic, and Finalizer graph.
- **Contextual AI chat** grounded by project tasks, implementation roadmap sections, and indexed repository code.
- **Implementation roadmaps** with versioned plans, phase sections, inline editing, and regeneration.
- **Project insights** for delivery metrics, distribution, burndown data, and AI-generated summaries.
- **Team invitations** with role assignment, expiring tokens, email delivery, and claim-on-signup behavior.
- **GitHub integration** for repository OAuth, full and incremental indexing, webhook processing, and commit-to-task matching.
- **Realtime task updates** backed by Supabase Realtime.
- **Background queues** for AI generation and GitHub indexing using Redis and BullMQ.

## Routes

### Public and authentication

| Route | Purpose |
| --- | --- |
| `/` | Landing page |
| `/sign-in` | Sign in |
| `/sign-up` | Create account |
| `/auth/callback` | Supabase OAuth and email callback |
| `/invite/[token]` | Accept a project invitation |

### Platform

| Route | Purpose |
| --- | --- |
| `/dashboard` | Project overview |
| `/projects/[projectId]/board` | Kanban board |
| `/projects/[projectId]/roadmap` | Implementation roadmap |
| `/projects/[projectId]/chat` | Project-grounded AI chat |
| `/projects/[projectId]/agent` | AI task generation |
| `/projects/[projectId]/insight` | Analytics and insights |
| `/projects/[projectId]/code` | GitHub repository integration |
| `/projects/[projectId]/settings` | Project settings |

### API

| Endpoint | Purpose |
| --- | --- |
| `GET /api/health` | Basic health check |
| `GET /api/rag/backfill` | Sync project tasks into Qdrant |
| `GET /api/auth/github/start` | Begin GitHub OAuth |
| `GET /api/auth/github/callback` | Complete GitHub OAuth |
| `POST /api/webhooks/github` | Receive signed GitHub webhook events |

## Architecture

```text
Browser
  │
  ├── Next.js App Router pages and server actions
  │
  ├── Supabase Auth and Realtime
  │
  ├── Drizzle ORM ── PostgreSQL
  │
  ├── Qdrant ── task, roadmap, and code embeddings
  │
  ├── Redis/BullMQ ── AI and GitHub workers
  │
  └── OpenAI-compatible chat ── OpenAI, Gemini, or Anthropic
                         │
                         └── GitHub OAuth, API, and webhooks
```

The domain logic is organized under `src/modules/*`. Shared infrastructure lives in `src/core/*`, reusable client utilities in `src/lib/*`, and Zustand stores in `src/stores/*`.

## Prerequisites

- Node.js 20 or newer
- npm
- PostgreSQL database, preferably Supabase
- Redis
- Qdrant
- Supabase project
- An API key for at least one supported AI provider

Docker is optional for application dependencies, but it is the simplest way to run Redis and Qdrant locally.

## Local Setup

### 1. Install dependencies

```powershell
git clone https://github.com/Hiitesh-g3/Stratos.git
cd Stratos
npm install
```

### 2. Start Redis and Qdrant

Redis:

```powershell
docker compose -f compose.redis.yml up -d
```

Qdrant:

```powershell
docker run --name nexus-qdrant -p 6333:6333 -v nexus-qdrant-data:/qdrant/storage qdrant/qdrant
```

### 3. Configure environment variables

Create `.env` in the repository root.

```env
# Database
DATABASE_URL=postgresql://postgres:password@localhost:5432/postgres

# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key

# Redis
REDIS_URL=redis://127.0.0.1:6379

# Qdrant
QDRANT_URL=http://localhost:6333
QDRANT_API_KEY=
EMBEDDING_MODEL=gemini-embedding-001
EMBEDDING_DIMENSIONS=768

# Choose: openai, gemini, or anthropic
AI_PROVIDER=openai
AI_TIMEOUT_MS=30000
AI_MAX_RETRIES=2

# OpenAI
OPENAI_API_KEY=
OPENAI_CHAT_MODEL=gpt-4o-mini
OPENAI_BASE_URL=https://api.openai.com/v1

# Gemini
GEMINI_API_KEY=
GEMINI_CHAT_MODEL=gemini-2.0-flash
GEMINI_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai

# Anthropic
ANTHROPIC_API_KEY=
ANTHROPIC_CHAT_MODEL=claude-3-5-sonnet-latest
ANTHROPIC_BASE_URL=https://api.anthropic.com/v1

# Optional rate limits
CHAT_RATE_LIMIT_REQUESTS=20
CHAT_RATE_LIMIT_WINDOW_MINUTES=1
AI_PROVIDER_RATE_LIMIT_REQUESTS=30
AI_PROVIDER_RATE_LIMIT_WINDOW_SECONDS=60
ARCHITECT_RATE_LIMIT_REQUESTS=5
ARCHITECT_RATE_LIMIT_WINDOW_SECONDS=300
```

Gemini embeddings require `GEMINI_API_KEY` even if the chat provider is OpenAI or Anthropic.

### 4. Run database migrations

```powershell
npm run db:migrate
```

To create migrations after changing `src/core/db/schema.ts`:

```powershell
npm run db:generate
```

Optional Drizzle Studio:

```powershell
npm run db:studio
```

### 5. Start the application

Development server:

```powershell
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

For the preflight startup flow:

```powershell
npm run start:all
```

This command checks PostgreSQL, Qdrant, Redis, and AI configuration, applies migrations, starts both BullMQ workers, starts Next.js, and triggers the task RAG backfill.

You can also start the services independently:

```powershell
npm run ai:worker
npm run queue:worker
npm run dev
```

## Supabase Configuration

Configure Supabase Auth redirect URLs in the project dashboard:

- `http://localhost:3000/auth/callback`
- Any deployed `/auth/callback` URL

Enable the authentication providers used by the application. The landing and sign-in flows use the Supabase server client and middleware session integration.

Supabase Realtime is used for live updates to tasks. Ensure the relevant database table and Realtime settings are enabled in your Supabase project.

## GitHub Integration

To enable repository connection and webhooks:

```env
GITHUB_CLIENT_ID=your-github-oauth-client-id
GITHUB_CLIENT_SECRET=your-github-oauth-client-secret
GITHUB_OAUTH_REDIRECT_URL=http://localhost:3000/api/auth/github/callback
GITHUB_WEBHOOK_SECRET=your-random-webhook-secret
APP_BASE_URL=http://localhost:3000
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

The GitHub OAuth callback stores repository connection data for the project. The GitHub settings UI can:

- select and connect a repository;
- create or update the webhook;
- run a full repository index;
- reindex changed files from push events;
- generate commit-to-task matches and auto-close matches with confidence above 90%.

For local webhook testing, expose port 3000 through a tunneling service and configure the public tunnel URL as the webhook target.

## Email Invitations

Invitation email is optional. Configure SMTP to send emails:

```env
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your-smtp-user
SMTP_PASS=your-smtp-password
INVITE_EMAIL_FROM=nexus@your-domain.com
APP_BASE_URL=http://localhost:3000
```

When SMTP is not configured, the application falls back to displaying and copying the invitation link.

## RAG Design

Stratos uses three Qdrant collections:

| Collection | Payload | Purpose |
| --- | --- | --- |
| `tasks` | project, status, priority | Task titles, descriptions, tags, and metadata |
| `roadmap` | project, phase, section type, version | Implementation-plan sections |
| `code_chunks` | project, filepath, language | Repository source chunks |

Task vectors are synchronized by `GET /api/rag/backfill`. AI chat retrieves relevant roadmap sections and code chunks, combines them with a board snapshot, and sends the grounded context to the selected chat provider.

The Architect graph retrieves project tasks and repository context, generates tasks, asks a critic node to review them, optionally revises them, and returns Zod-validated output.

## Database

The schema is defined in [src/core/db/schema.ts](src/core/db/schema.ts). It includes project, membership, invitation, task, dependency, event, chat, roadmap, GitHub, queue status, and AI evaluation tables.

Migrations are stored in [drizzle/](drizzle/) and managed with drizzle-kit.

## Testing and Validation

Run unit tests:

```powershell
npm test
```

Run lint:

```powershell
npm run lint
```

Run the production build:

```powershell
npm run build
```

The test suite currently covers dependency graphs, queue helpers, GitHub chunking and file filtering, webhook verification, and Redis URL configuration.

## Project Structure

```text
src/
├── app/                 Next.js routes and API handlers
├── components/          Layout, shared, and UI components
├── core/
│   ├── ai/              Chat, provider, and embedding logic
│   ├── auth/           Authentication and role helpers
│   ├── db/             Drizzle schema and database queries
│   ├── queue/          Redis and BullMQ queue helpers
│   └── redis/          Redis-backed utilities
├── lib/                 Supabase clients and shared hooks/utilities
├── modules/             Feature domains and server actions
└── stores/              Zustand application state
scripts/
├── ai-worker.ts         BullMQ AI worker
├── github-worker.ts     BullMQ GitHub worker
└── start-all.mjs        Development preflight and startup
drizzle/                 SQL migrations and Drizzle metadata
```

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Create a production build |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint |
| `npm test` | Run the Vitest suite |
| `npm run db:generate` | Generate a Drizzle migration |
| `npm run db:migrate` | Apply database migrations |
| `npm run db:studio` | Open Drizzle Studio |
| `npm run ai:worker` | Start the AI BullMQ worker |
| `npm run queue:worker` | Start the GitHub BullMQ worker |
| `npm run start:all` | Run preflight checks and start all local processes |

## Further Documentation

- [Project_details/implementation.md](Project_details/implementation.md) — implementation reference
- [Project_details/progress.md](Project_details/progress.md) — implementation progress
- [Project_details/Nexus AI Project Management Roadmap.pdf](Project_details/Nexus%20AI%20Project%20Management%20Roadmap.pdf) — project roadmap

## License

No license file is currently included. Add a license before distributing or publishing this project.
