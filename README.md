<p align="center">
  <img src="artifacts/pixel-quest/public/logo.svg" width="84" alt="Pixel Quest logo" />
</p>

<h1 align="center">Pixel Quest</h1>

<p align="center">
  A retro RPG habit tracker that turns real discipline into character progress.<br />
  Complete habits, earn XP and Gold, defeat task bosses, and unlock rewards you choose for your real life.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/🏆_Best_Design-Hacktoberfest_Hack_Day_Istanbul_2026-E8463A?style=for-the-badge" alt="Best Design — Hacktoberfest Hack Day Istanbul 2026" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/Expo-mobile-000020?logo=expo" alt="Expo" />
  <img src="https://img.shields.io/badge/Express-5-000000?logo=express" alt="Express 5" />
  <img src="https://img.shields.io/badge/PostgreSQL-Drizzle-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL + Drizzle" />
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/AI-Gemma_4_·_Gemini-8E75B2?logo=google&logoColor=white" alt="Gemma 4 and Gemini" />
</p>

---

## 🏆 Award

**Pixel Quest won _Best Design_** at **Hacktoberfest Hack Day Istanbul × Hadith Tech** on **October 24, 2026**. The event was powered by **MLH × DEV**, with **DigitalOcean** as presenting partner.

<p align="center">
  <img src="docs/assets/hacktoberfest-best-design.jpg" width="640" alt="Hacktoberfest 2026 Certificate of Achievement — Best Design — Basel Badrieh — Pixel Quest" />
</p>

---

## The problem

Most habit trackers are checklists. A checkmark gives no sense of progress, missing a day has no consequence, and motivation fades within a week.

## The solution

Pixel Quest makes your life the game. Every habit trains a stat, every completed day earns XP and Gold, and skipping a mandatory habit costs HP. Weekly task bundles become **bosses** you defeat by actually finishing the work. The best part: **you decide the real-life rewards**, such as a coffee, a meal or a new book. They unlock only once you have earned them.

## Choose your world

Six visual themes are picked during onboarding and synced across devices:

<table>
  <tr>
    <td align="center"><img src="artifacts/pixel-quest/public/onboarding/theme-retro.png" alt="Retro theme" /><br /><sub>Retro</sub></td>
    <td align="center"><img src="artifacts/pixel-quest/public/onboarding/theme-cyberpunk.png" alt="Cyberpunk theme" /><br /><sub>Cyberpunk</sub></td>
    <td align="center"><img src="artifacts/pixel-quest/public/onboarding/theme-anime.png" alt="Anime theme" /><br /><sub>Anime</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="artifacts/pixel-quest/public/onboarding/theme-cozy.png" alt="Cozy theme" /><br /><sub>Cozy</sub></td>
    <td align="center"><img src="artifacts/pixel-quest/public/onboarding/theme-parchment.png" alt="Parchment theme" /><br /><sub>Parchment</sub></td>
    <td align="center"><img src="artifacts/pixel-quest/public/onboarding/theme-brutalist.png" alt="Brutalist theme" /><br /><sub>Brutalist</sub></td>
  </tr>
</table>

## Features

### 🎮 RPG progression
- **XP and levels:** each level needs `level × 100` XP. New avatars unlock at levels 1, 5, 10 and 20.
- **Stats:** every habit trains **STR**, **INT** or **WIS**, shown on a radar chart.
- **HP and fainting:** each missed mandatory habit costs 10 HP at local midnight. At 0 HP you faint, which halves your XP for 6 hours before you recover.
- **Streak multipliers:** XP is multiplied by ×1.2 from a 3-day streak and by ×1.5 from a 7-day streak.

### ⚔️ Habits, quests and bosses
- Scheduled habits, either yes/no or numeric with partial progress, plus 30-day history and streaks.
- Quests with fixed payouts by difficulty.
- **Task bosses:** weekly bundles and overdue backlogs turn into bosses. Each finished task deals 25 damage, and defeating a boss drops bonus Gold and a rare **Star Relic**.
- Inventory, a merchant shop and usable equipment.

### 🎁 Real-life rewards
- You define your own rewards, with **AND-gated conditions** (level + streak + Gold) that must all be met.
- Claim history and virtual savings.
- An optional daily chest that shows its probabilities openly. It is never a paid draw.

### 🤖 AI assistance
- **Smart autofill** for habits, quests and rewards, powered by **Gemma 4**.
- **Voice entry** (Gemini 2.5 Flash): speak your tasks, review each extracted item in an editable preview, and nothing is saved until you confirm.
- **Photo proof** (Gemini 2.5 Flash) for verifying habits.
- Requests are rate-limited, and transcripts are never logged.

### 🧭 Onboarding and polish
- A five-step RPG onboarding where you pick your theme, focus stat, first habit and first reward. Drafts are saved with revision checks, so editing from two tabs can't overwrite progress.
- Weekly progress reports and a downloadable pixel **player card**.
- Sound and scanline preferences, plus browser reminders.
- Arabic input supported. The web layout is responsive, and an Expo mobile companion app is included.

## Architecture

```mermaid
flowchart LR
  subgraph Clients
    WEB["Web app<br/>React 19 · Vite · Tailwind"]
    MOB["Mobile app<br/>Expo"]
  end

  SPEC["OpenAPI spec<br/>(source of truth)"]
  GEN["Orval codegen<br/>React Query hooks + Zod"]
  API["API server<br/>Express 5"]
  ENGINE["RPG rule engine<br/>transactional"]
  DB[("PostgreSQL<br/>Drizzle ORM")]
  AUTH["Clerk<br/>accounts"]
  AI["Google AI<br/>Gemma 4 · Gemini 2.5 Flash"]

  SPEC --> GEN
  GEN --> WEB
  GEN --> API
  WEB --> API
  MOB --> API
  WEB --> AUTH
  MOB --> AUTH
  API --> ENGINE --> DB
  API --> AI
```

- **Contract-first:** `lib/api-spec/openapi.yaml` is the single source of truth. Orval generates both the typed React Query client and the server-side Zod validators from it.
- **Transactional rule engine:** every reward, payout and penalty runs inside a database transaction. The first payout for a completion is frozen, so undo/redo can't be used to farm XP.
- **Time-zone correct:** daily settlement uses each user's IANA time zone and the habit schedule as it was on each past day. New rules never penalize days that came before them.

## Tech stack

| Area | Tech |
|---|---|
| Web | React 19 · Vite · Tailwind CSS · Wouter · TanStack Query |
| Mobile | Expo (React Native) |
| API | Node.js 24 · Express 5 · esbuild |
| Data | PostgreSQL · Drizzle ORM · `drizzle-zod` |
| Contracts | OpenAPI · Orval · Zod v4 |
| Auth | Clerk |
| AI | Gemma 4 (autofill) · Gemini 2.5 Flash (voice, photo proof) |
| Monorepo | pnpm workspaces · TypeScript 5.9 |

## Project structure

```
artifacts/
├─ pixel-quest/          # Web app: Camp, Habits, Quests, Inventory, Rewards, Journal, Profile
├─ pixel-quest-mobile/   # Expo mobile companion
└─ api-server/           # Express API + RPG rule engine
lib/
├─ api-spec/             # OpenAPI contract + Orval config
├─ api-client-react/     # Generated React Query client
├─ api-zod/              # Generated Zod validators
└─ db/                   # Drizzle schema + migrations
```

## Getting started

**Requirements:** Node.js 24, pnpm, a PostgreSQL database and a Clerk application.

```bash
git clone https://github.com/Basel-brg/Pixel-Quest-Habit-Tracker.git
cd Pixel-Quest-Habit-Tracker
pnpm install

export DATABASE_URL="postgresql://..."
pnpm --filter @workspace/db run migrate:onboarding   # run before schema push on older databases
pnpm --filter @workspace/db run push

pnpm --filter @workspace/api-server run dev          # API
pnpm --filter @workspace/pixel-quest run dev         # Web app
pnpm --filter @workspace/pixel-quest-mobile run dev  # Mobile (Expo)
```

| Command | Purpose |
|---|---|
| `pnpm run typecheck` | Type-check every package |
| `pnpm run build` | Typecheck and build everything |
| `pnpm --filter @workspace/api-server run test:rpg` | RPG regression suite against a real database |
| `pnpm run test:security` | Dependency exploit regression checks |
| `pnpm --filter @workspace/api-spec run codegen` | Regenerate clients and validators from OpenAPI |

## Testing

The RPG regression suite runs against a **real database** with isolated temporary accounts. It covers calendar math, the economy, account isolation, migrations, revision conflicts, duplicate-request replay, complete/skip races and reward gating. Separate suites cover voice intake, the AI assistants and dependency security.

---

<p align="center"><sub>Built by <a href="https://github.com/Basel-brg">Basel Badrieh (BRG)</a> · 🏆 Best Design, Hacktoberfest Hack Day Istanbul 2026</sub></p>
