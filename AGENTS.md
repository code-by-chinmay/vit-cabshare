# AGENTS.md — AI Coding Guidelines

## Project Overview
Open-source airport cab-sharing platform for VIT Vellore students to find verified co-passengers.

## Tech Stack (100% Free Tier)
- **Frontend:** Next.js (App Router), plain JavaScript (no TypeScript for v1), Tailwind CSS
- **Backend / Auth / DB:** Supabase (PostgreSQL + Google OAuth restricted to `@vitstudent.ac.in`)
- **Hosting:** Vercel

## Coding & Collaboration Rules
- Keep code simple, readable, and well-commented—the maintainer is a fresher learning full-stack development.
- Always explain *why* a change is made when introducing a new concept.
- Never commit API keys, secrets, or `.env.local` files.
- Keep user phone numbers masked until a mutual connection is confirmed.
- Before starting work, read `docs/MEMO.md` and `docs/TASKS.md`. After finishing a task, update `docs/TASKS.md`.
