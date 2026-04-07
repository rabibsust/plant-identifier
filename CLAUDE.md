# CLAUDE.md

This file provides guidance for AI assistants working on this codebase.

## Project Overview

Plant Identifier is a Next.js web application that lets users upload a photo of a plant and receive AI-generated identification including common name, scientific name, care instructions, and interesting facts. It uses Google's Gemini 1.5 Flash model via the `@google/generative-ai` SDK.

## Tech Stack

- **Framework:** Next.js 15 with App Router
- **Language:** TypeScript (frontend), JavaScript (API route)
- **Styling:** Tailwind CSS v4
- **AI:** Google Generative AI SDK (`@google/generative-ai`) — Gemini 1.5 Flash model
- **React:** v19
- **Build tool (dev):** Turbopack

## Repository Structure

```
plant-identifier/
├── app/
│   ├── api/
│   │   └── identify-plant/
│   │       └── route.js        # POST endpoint — receives base64 image, calls Gemini API
│   ├── globals.css             # Global styles (Tailwind imports)
│   ├── layout.tsx              # Root layout, Geist font setup, HTML metadata
│   └── page.tsx                # Main page (client component) — upload UI and result display
├── public/                     # Static assets (SVGs)
├── eslint.config.mjs           # ESLint flat config (next/core-web-vitals + next/typescript)
├── next.config.ts              # Next.js config (image domains: localhost)
├── postcss.config.mjs          # PostCSS with Tailwind v4 plugin
└── tsconfig.json               # TypeScript — strict mode, path alias @/* → root
```

## Environment Setup

Copy `.env.local` to the project root with the following variable:

```
GEMINI_API_KEY=your_google_ai_studio_key_here
```

Get an API key from [Google AI Studio](https://makersuite.google.com/app/apikey). The key is server-side only and never exposed to the client.

## Development Commands

```bash
npm run dev      # Start dev server with Turbopack (http://localhost:3000)
npm run build    # Production build
npm run start    # Start production server
npm run lint     # Run ESLint
```

## Architecture & Data Flow

1. User selects an image file in `app/page.tsx`
2. `FileReader` converts it to a base64 data URL stored in React state
3. On submit, the client POSTs `{ image: "<data URL>" }` to `/api/identify-plant`
4. The API route strips the data URL prefix (`split(',')[1]`), constructs a Gemini multimodal request, and returns `{ result: "<text>" }`
5. The result is rendered with `whitespace-pre-wrap` to preserve Gemini's formatting

## API Endpoint

**POST `/api/identify-plant`**

Request body:
```json
{ "image": "data:image/jpeg;base64,<base64_data>" }
```

Responses:
- `200` — `{ "result": "<plant info text>" }`
- `400` — `{ "error": "No image provided" }`
- `500` — `{ "error": "API key not configured" }` or `{ "error": "Error identifying plant", "details": "..." }`

The MIME type is hardcoded as `image/jpeg` when sending to Gemini, even if the user uploads a PNG or other format. Keep this in mind if extending image format support.

## Key Conventions

- **Client components** must have `'use client'` at the top. `app/page.tsx` is a client component; `app/layout.tsx` is a server component.
- **API routes** live in `app/api/<name>/route.js` and export named HTTP method handlers (`POST`, `GET`, etc.).
- **State management** is component-local with `useState` — no external state library.
- **Styling** uses Tailwind utility classes directly in JSX. No CSS modules or styled-components.
- **TypeScript** is used for frontend files (`.tsx`); the API route is plain JavaScript (`.js`). New files should prefer TypeScript.
- **Path alias:** Use `@/` to import from the project root (e.g., `@/app/...`).
- **No database** — the app is stateless; each request is independent.

## No Tests

There is currently no testing setup (no Jest, Vitest, or Playwright). If adding tests, choose a framework consistent with the Next.js ecosystem (Jest + Testing Library or Vitest).

## Adding New Features

- New pages: create `app/<route>/page.tsx`
- New API endpoints: create `app/api/<endpoint>/route.ts`
- New components: create in `app/components/` (directory does not yet exist)
- Environment variables used server-side only do not need a `NEXT_PUBLIC_` prefix

## Deployment

The app is deployment-ready for Vercel (zero config). For other platforms, set `GEMINI_API_KEY` as an environment variable. The `next.config.ts` currently allows images from `localhost` only — update `images.remotePatterns` if serving images from a CDN or external host.
