# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

`AGENTS.md` is shared with other coding agents and holds the Next.js rule: this project runs Next.js 16.2, so check `node_modules/next/dist/docs/` before relying on remembered Next.js APIs. Keep that file.

## Commands

Use Node 20.x (`.nvmrc`, `engines`). On this machine the default `node` is v14, which fails on Prisma with `Unexpected token '??='`, so run `nvm use` first.

- `npm install`: `postinstall` runs `prisma generate`, which writes the client to `src/generated/prisma` (git-ignored). Import it from `@/generated/prisma`, not `@prisma/client`.
- `npm run dev`: dev server on http://localhost:3000.
- `npm run lint`: ESLint. There's no test runner and no separate typecheck script; use `npx tsc --noEmit` for types.
- `npx prisma migrate dev --name <change>`: after editing `prisma/schema.prisma`, creates and applies a migration.
- `npm run build`: **applies migrations before building.** It runs `scripts/verify-database-url.mjs` (fails unless `DATABASE_URL` is `postgres://` or `postgresql://`), then `prisma migrate deploy` against that database, then `next build`. This is how Vercel deploys migrate. Locally it migrates whatever database `.env` points to, so use `npx next build` to compile without touching the database.

Pushing to `main` deploys the live demo on Vercel (taskhub-blue-seven.vercel.app).

## Architecture

The app is a hub of independent tools. `src/components/FeatureHub.tsx` is the landing page, and each tool has a page under `src/app/<tool>/`, an API under `src/app/api/<tool>/`, and logic under `src/lib/<tool>/`. The tools are Task Hub (`taskhub`), SQL Query (`sql-query`), Department playbooks (`playbooks`), Corpus Builder (`corpus-builder`), Pitch Coach (`pitch-coach`) and Joke Agents (`joke-agents`). Multi-Agent Assessment is a sub-page at `src/app/taskhub/multi-agent-assessment/` with its API at `src/app/api/multi-agent-assessment/`. API routes do the work and pages call them with `fetch`.

### AI calls and bring-your-own-key

The public demo runs on visitors' own keys (bring-your-own-key, or BYOK), so every AI route must accept a key from the request.

- **Browser side:** `UserOpenAIKeyProvider.tsx` keeps a user's OpenAI and Anthropic keys in `localStorage`. `useOpenAIFetchHeaders()` returns them as the `X-OpenAI-Key` and `X-Anthropic-Key` headers; spread it into every AI `fetch`.
- **Server side:** a route calls `resolveOpenAIKeyFromRequest(req)` (`src/lib/openaiRequestKey.ts`) or `resolveAnthropicKeyFromRequest(req)` (`src/lib/anthropicRequestKey.ts`). Each prefers the header and falls back to `OPENAI_API_KEY` or `ANTHROPIC_API_KEY`. If neither exists, the route returns an error before calling the model. Pass the resolved key down as `apiKey`.
- **OpenAI** goes through `chatCompletion` / `chatCompletionMessages` in `src/lib/agents/openai.ts`. They call the REST API with `fetch`; no SDK is installed. The model comes from `OPENAI_CHAT_MODEL` (default `gpt-4o-mini`).
- **Anthropic** goes through `anthropicMessage` in `src/lib/anthropic.ts`, which throws `AnthropicKeyMissingError` when it has no key. The model comes from `ANTHROPIC_MODEL`. Multi-Agent Assessment and Pitch Coach feedback use it.
- Read every server env var through the getters in `src/lib/env.ts`.
- Agents usually ask for JSON. Run model output through `stripJsonFence` before `JSON.parse`. On the client, read API responses with `readJsonResponse`.

### Task Hub data flow

- **Models:** `Task` has many `TaskSchedule` rows (weekday plus optional `HH:MM`) and many `TaskCompletionLog` rows. `DailyReport` stores the daily summaries.
- **Slots:** `src/lib/schedule.ts` turns schedules into today's slots in `TASKHUB_TIMEZONE` (default UTC). Date keys come from `dateKeyInTz`, never from server-local dates.
- **Snapshot:** `buildDashboardSnapshot()` in `src/lib/data.ts` loads tasks with their logs and calls `snapshotForAgents`. The monitor agent, daily summary agent, voice assistant and `/api/snapshot` all read this snapshot, so a change to its shape affects all four.

### Other tools

- **Playbooks:** a supervisor uploads JSON (`docs/playbooks/FORMAT.md`, parsed by `parseUpload.ts`). `expandPlaybookAgent.ts` expands the steps, and assignments create per-worker tokens. Workers open `/api/playbooks/worker/[token]` with no login, and `notifyWorkers.ts` sends the link through Resend (email) or Twilio (SMS). The links use `getAppBaseUrl()`.
- **SQL Query:** `nlToSqlAgent` writes SQL and `sqlReviewAgent` checks it for safety. The SQL is never executed in the app.
- **Corpus Builder:** runs files through `src/lib/corpusBuilder/pipeline.ts` and writes uploads and outputs to `.data/corpus-builder/` on local disk (git-ignored). Those files don't persist on serverless hosts.
- **Pitch Coach:** audio never leaves the browser. `src/lib/pitchCoach/detect.ts` detects notes with Spotify Basic Pitch on TensorFlow.js (model in `public/basic-pitch/`) plus YIN refinement, and `analysis.ts` aligns them to the target notes. Only the numeric report goes to `/api/pitch-coach/feedback` for Claude coaching, and the page falls back to built-in feedback without a key. `public/pitch-coach/` has a sample recording.
- **Voice:** `VoiceAssistantProvider` and `GlobalVoiceChrome` use the browser Web Speech API and `/api/voice/chat` (`voiceAssistantTurn.ts`). They can create tasks through `parseTasksFromSpeech.ts`.

## Database and deployment notes

- PostgreSQL only. SQLite `file:` URLs are rejected. `prisma.config.ts` uses the `classic` engine.
- The app connects with `DATABASE_URL`. Migrations use `DIRECT_URL` when it's set and fall back to `DATABASE_URL` otherwise. This is set in `prisma.config.ts`, which overrides the schema's connection URLs for the migrate engine, so change connection settings there rather than in `schema.prisma`. With a Neon pooler URL in `DATABASE_URL`, set `DIRECT_URL` to Neon's direct URL to avoid P1002 timeouts.
- Prisma CLI commands print "skipping environment variable loading" because `prisma.config.ts` loads `.env` itself through `dotenv/config`.
- `.env.example` lists every variable the app reads. `VERCEL.md` explains the Vercel setup and the common P1002 and P1012 errors.
