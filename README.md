# Meet.AI: Video Calls with Custom AI Agents

A full-stack SaaS app where users build their own **AI agents** (for example, an interview coach, a language tutor, or a sales-call practice partner) and then **talk to them live over video**. Each agent joins the call as a real participant, speaks through the **OpenAI Realtime API**, and follows the instructions its creator wrote. When the call ends, the recording and transcript are saved automatically, and a **background job** turns the transcript into a structured AI summary.

Built with **Next.js 15**, **React 19**, **TypeScript**, **tRPC**, **Drizzle ORM** on **Neon Postgres**, **Better Auth**, **Stream Video**, and **Inngest**.

<!-- Add a live demo link and screenshots/GIF here, e.g.:
**Live demo:** https://your-app.vercel.app
![Call with an AI agent](./docs/call.png)
-->

---

## Highlights

- **Real-time voice AI on video calls.** Creating a meeting also creates a Stream video call with transcription and 1080p recording turned on automatically. When the user joins, a Stream webhook brings in an OpenAI Realtime agent configured with that agent's own instructions.
- **Event-driven meeting lifecycle.** A signed Stream webhook moves each meeting through `upcoming → active → processing → completed`. It also ends the call when the user leaves and saves the recording and transcript URLs when they're ready.
- **Durable background processing with Inngest.** Once a transcript is ready, a step-based Inngest function downloads it (stored as JSONL), parses it, replaces speaker IDs with the names of the user and the agent, summarizes it with a GPT-4o-mini agent built on Inngest AgentKit, and saves the result. Because each step is retried on its own, a slow LLM call or a network error doesn't lose progress.
- **End-to-end type safety.** tRPC v11 with TanStack Query shares types from the database schema (Drizzle) through the API to React components. Zod validates input on both client and server.
- **Server-side prefetching.** Server Components prefetch tRPC queries and hand them to the client with a `HydrationBoundary`. Client views read them with `useSuspenseQuery` inside Suspense and error boundaries, so pages render with data already loaded and show proper loading and error states.
- **Authentication.** Better Auth with email and password plus Google and GitHub sign-in, stored in Postgres through the Drizzle adapter. A `protectedProcedure` tRPC middleware checks every request, and every query is filtered by the signed-in user's ID.
- **Polished dashboard UX.** Search, filtering, and pagination kept in the URL (with `nuqs`), a ⌘K command palette, data tables, dialogs on desktop that become drawers on mobile, confirmation prompts, auto-generated avatars (DiceBear), and toast notifications.

---

## Tech Stack

| Layer | Tools |
|---|---|
| Framework | Next.js 15 (App Router, Server Components, Route Handlers), React 19, TypeScript |
| API | tRPC v11, TanStack React Query, Zod |
| Database | PostgreSQL on Neon (serverless driver), Drizzle ORM and Drizzle Kit |
| Auth | Better Auth (email/password, Google, GitHub) |
| Video & realtime AI | Stream Video (React SDK and Node SDK), OpenAI Realtime API through Stream |
| Background jobs & LLM | Inngest, Inngest AgentKit, OpenAI GPT-4o-mini |
| UI | Tailwind CSS v4, shadcn/ui (Radix), TanStack Table, lucide-react, DiceBear avatars, Sonner toasts |
| URL state | nuqs |

---

## How It Works

```mermaid
sequenceDiagram
    actor User
    participant App as Next.js app (tRPC)
    participant DB as Postgres (Neon)
    participant Stream as Stream Video
    participant WH as /api/webhook
    participant OAI as OpenAI Realtime
    participant Inngest as Inngest job

    User->>App: Create meeting (choose agent)
    App->>DB: Insert meeting (status: upcoming)
    App->>Stream: Create call (auto transcription + recording), register agent as a Stream user
    User->>App: Join call from the lobby
    App->>Stream: Issue a user token (tRPC generateToken)
    Stream->>WH: call.session.started (signed)
    WH->>DB: status → active
    WH->>OAI: Connect realtime agent with its instructions
    User-)OAI: Live voice conversation
    User->>Stream: Leave call
    Stream->>WH: participant_left → end call, then session.ended
    WH->>DB: status → processing
    Stream->>WH: transcription_ready / recording_ready
    WH->>DB: Save transcript and recording URLs
    WH->>Inngest: Send event "meetings/processing"
    Inngest->>Inngest: Fetch JSONL → parse → attach speaker names
    Inngest->>DB: Save AI summary, status → completed
```

### Meeting statuses

```mermaid
stateDiagram-v2
    [*] --> upcoming
    upcoming --> active: call.session.started
    active --> processing: call.session.ended
    processing --> completed: summary saved by Inngest
    upcoming --> cancelled
```

Every webhook request is checked with Stream's signature verification before anything happens. The `session.started` handler also ignores meetings that are already active, processing, completed, or cancelled, so a repeated webhook can't restart a meeting.

---

## Data Model

| Table | Purpose |
|---|---|
| `user`, `session`, `account`, `verification` | Better Auth tables |
| `agents` | `name` and `instructions` (the agent's system prompt), owned by a user |
| `meetings` | `name`, `agentId`, `status` (Postgres enum), `startedAt`, `endedAt`, `transcriptUrl`, `recordingUrl`, `summary` |

IDs are generated with `nanoid`, and deleting a user cascades to that user's agents and meetings. Meeting duration is calculated in SQL (`EXTRACT(EPOCH FROM ended_at - started_at)`).

### tRPC API

| Router | Procedures |
|---|---|
| `agents` | `getMany` (search and pagination), `getOne`, `create`, `update`, `remove` |
| `meetings` | `getMany` (search, status and agent filters, pagination), `getOne`, `create`, `update`, `remove`, `generateToken` |

---

## Project Structure

The code is organized **by feature**: each domain keeps its server procedures, Zod schemas, types, hooks, and UI together.

```
src/
├── app/
│   ├── (auth)/              # Sign-in and sign-up pages
│   ├── (dashboard)/         # Home, agents, agents/[agentId], meetings, meetings/[meetingId]
│   ├── call/[meetingId]/    # Full-screen video call
│   └── api/
│       ├── auth/[...all]/   # Better Auth handler
│       ├── trpc/[trpc]/     # tRPC handler
│       ├── webhook/         # Stream Video webhook (signature-verified)
│       └── inngest/         # Inngest function endpoint
├── modules/
│   ├── agents/              # server/procedures.ts, schema.ts, params.ts, hooks/, ui/{views,components}
│   ├── meetings/            # Same layout, plus status views (upcoming, active, processing, cancelled)
│   ├── call/                # Stream call: connect → lobby → active → ended
│   ├── dashboard/           # Sidebar, navbar, ⌘K command palette, user menu
│   ├── auth/  home/
├── inngest/                 # Inngest client and meeting-processing function (AgentKit summarizer)
├── trpc/                    # init (context, protectedProcedure), routers, server/client helpers
├── db/                      # Drizzle client and schema
├── lib/                     # Better Auth config, Stream server client, avatar generator
└── components/              # Shared UI: data table, pagination, empty/error/loading states, responsive dialog
```

---

## Running Locally

### Prerequisites
- Node.js 18+
- A Postgres database ([Neon](https://neon.tech) recommended)
- A [Stream](https://getstream.io) Video app and an [OpenAI](https://platform.openai.com) API key
- Google and/or GitHub OAuth apps (optional; email and password work without them)
- [ngrok](https://ngrok.com) or another tunnel so Stream can reach your local webhook

### 1. Install
```bash
git clone https://github.com/dillonpath/aiapp.git
cd aiapp
npm install --legacy-peer-deps   # the Stream SDKs have conflicting peer-dependency ranges
```

### 2. Environment variables
Create `.env`:

```env
DATABASE_URL=

BETTER_AUTH_SECRET=
BETTER_AUTH_URL=http://localhost:3000
NEXT_PUBLIC_API_URL=http://localhost:3000

GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

NEXT_PUBLIC_STREAM_VIDEO_API_KEY=
STREAM_VIDEO_SECRET_KEY=

OPENAI_API_KEY=
```

### 3. Create the database schema
```bash
npm run db:push        # drizzle-kit push
npm run db:studio      # optional: browse the data
```

### 4. Run everything (three terminals)
```bash
npm run dev                       # Next.js at http://localhost:3000
npx inngest-cli@latest dev        # Inngest dev server at http://localhost:8288
ngrok http 3000                   # public URL for the Stream webhook
```
In the Stream dashboard, set the webhook URL to `https://<your-ngrok-domain>/api/webhook`.

> The `npm run dev:webhook` script starts ngrok on a reserved static domain. Change it to your own domain or use the plain `ngrok http 3000` command above.

---

## Status & Roadmap

**Working now:** authentication, agent CRUD, meeting CRUD with filters, live video calls with a voice AI agent, automatic recording and transcription, the webhook-driven status changes, and AI summaries generated in the background.

**Next up:**
- A completed-meeting view with tabs for the summary, transcript (searchable), and recording playback
- "Ask AI" chat about a past meeting, with the transcript as context
- Working "Cancel meeting" action
- Dashboard home page with usage stats
- Subscriptions and usage limits behind the "Upgrade" page
