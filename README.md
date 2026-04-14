# Bankside Director

## Overview

A localhost web app to plan video shots before a trip/session and log captured clips afterwards. Designed to gradually improve filming quality for cinematic nature and fishing content.

---

## Tech Stack

| Layer | Choice | Reason |
|---|---|---|
| Framework | Next.js + TypeScript | Full-stack in one project |
| Database | SQLite | Local, zero setup, just a file |
| ORM | Prisma | Clean TypeScript-friendly queries |
| Styling | Tailwind CSS | Fast, utility-first |
| Hosting | Localhost:3000 | Simple, no deployment needed |

---

## Folder Structure

```
fishing-planner/
├── prisma/
│   ├── schema.prisma        # Database schema
│   └── dev.db               # SQLite database file (auto-generated)
├── src/
│   ├── app/
│   │   ├── page.tsx         # Home — session list
│   │   ├── sessions/
│   │   │   └── [id]/
│   │   │       ├── page.tsx         # Session detail
│   │   │       ├── planner/
│   │   │       │   └── page.tsx     # Shot planner
│   │   │       └── logger/
│   │   │           └── page.tsx     # Clip logger
│   │   └── api/
│   │       ├── sessions/
│   │       │   └── route.ts         # GET, POST sessions
│   │       ├── shots/
│   │       │   └── route.ts         # GET, POST planned shots
│   │       └── clips/
│   │           └── route.ts         # GET, POST clips
│   ├── components/
│   │   ├── SessionCard.tsx
│   │   ├── ShotItem.tsx
│   │   └── ClipItem.tsx
│   └── lib/
│       └── prisma.ts        # Prisma client singleton
├── .env                     # DATABASE_URL
└── package.json
```

---

## Database Schema

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")
}

model Session {
  id           Int           @id @default(autoincrement())
  name         String        // e.g. "Vltava May 2026"
  date         DateTime
  location     String
  type         String        // "fishing" | "travel"
  folderPath   String?       // D:/FishingVideos/2026_05_Vltava/exported/
  status       String        @default("planned") // "planned" | "filmed" | "editing" | "done"
  createdAt    DateTime      @default(now())
  plannedShots PlannedShot[]
  clips        Clip[]
}

model PlannedShot {
  id          Int      @id @default(autoincrement())
  sessionId   Int
  session     Session  @relation(fields: [sessionId], references: [id])
  shotType    String   // see shot type list below
  description String
  camera      String   // "insta360" | "gopro" | "dji" | "any"
  priority    String   @default("nice_to_have") // "must_have" | "nice_to_have"
  captured    Boolean  @default(false)
  clips       Clip[]
}

model Clip {
  id            Int          @id @default(autoincrement())
  sessionId     Int
  session       Session      @relation(fields: [sessionId], references: [id])
  plannedShotId Int?
  plannedShot   PlannedShot? @relation(fields: [plannedShotId], references: [id])
  filename      String       // clip_001.mp4
  fullPath      String       // D:/FishingVideos/.../clip_001.mp4
  camera        String       // "insta360" | "gopro" | "dji"
  status        String       // "hero" | "keep" | "bin"
  length        String?      // "8s", "00:12"
  notes         String?
  createdAt     DateTime     @default(now())
}
```

---

## Module 1 — Shot Planner

### Purpose
Plan what shots to capture before leaving for a trip or fishing session.

### MVP Features

**Session management**
- Create new session with: name, date, location, type (fishing / travel)
- View all sessions on home page
- Edit or delete a session
- Session status badge: planned / filmed / editing / done

**Shot planning**
- Add planned shots to a session
- Per shot fields:
  - Shot type (from preset list below)
  - Description (free text)
  - Camera: Insta360 / GoPro / DJI / Any
  - Priority: must have / nice to have
  - Captured checkbox
- Load fishing or travel preset template in one click

**Export checklist**
- Export session shot list as a `.md` or `.txt` file
- Format: simple checklist with checkboxes
- Example output:

```
# Vltava May 2026 — Shot Checklist

## Must Have
- [ ] Wide river establishing shot [DJI]
- [ ] Fish in net close up [Insta360]
- [ ] Rod bending action [GoPro]
- [ ] Fish release underwater [Insta360]

## Nice to Have
- [ ] Golden hour bankside [Any]
- [ ] Bite alarm detail [GoPro]
- [ ] Walking to swim transition [Insta360]
- [ ] Night atmosphere — bite alarm lights [GoPro]
```

- User sends this file to their own email to open on phone at the lake

---

## Module 2 — Clip Logger

### Purpose
After returning from a trip, log all exported clips and build an edit plan.

### MVP Features

**Clip management**
- Set session folder path (D:/FishingVideos/session_name/exported/)
- Manually add clips by filename
- Per clip fields:
  - Filename
  - Camera (Insta360 / GoPro / DJI)
  - Status: Hero / Keep / Bin
  - Length
  - Notes (e.g. "trim first 3 seconds", "shaky — bin")
  - Link to planned shot (optional dropdown)

**Planned shot coverage**
- Show which planned shots have clips linked
- Highlight gaps — planned shots with no clip linked
- Example: "Rod bending action — no clip captured"

**Stats summary**
- Total clips logged
- Heroes / Keepers / Bins count
- Planned shots covered vs missed

**Export edit plan**
- Export a text summary to paste into Claude for edit planning
- Example output:

```
# Vltava May 2026 — Edit Plan

## Hero Shots (4)
- clip_003.mp4 — Fish in net close up — Insta360 — trim first 2s
- clip_007.mp4 — Rod bending — GoPro — use full clip
- clip_012.mp4 — Golden hour bankside — Insta360
- clip_019.mp4 — Fish release — Insta360

## Keep (8)
- clip_001.mp4 — Wide river establishing — DJI drone
...

## Missed Planned Shots
- Bite alarm detail — not captured
- Walking to swim transition — not captured
```

---

## Module Connection

Sessions are the link between both modules:

```
Session created
    │
    ├── Planner → add planned shots → export checklist → go film
    │
    └── Logger → log clips → link to planned shots → export edit plan
```

Each session shows:
- How many shots were planned
- How many clips were logged
- Coverage percentage

---

## Shot Type Templates

### Fishing Session Presets

| Shot Type | Description | Camera | Priority Default |
|---|---|---|---|
| Establishing — wide | Wide river or lake panorama | DJI | Must have |
| Establishing — bankside | Your swim from behind, rods in water | Insta360 / GoPro | Must have |
| Water surface | Ripples, reflections, misty surface | Insta360 / DJI | Nice to have |
| Setup | Rod setup, bait prep, gear laid out | GoPro / Insta360 | Nice to have |
| Cast | Full cast — rod loading and release | GoPro | Must have |
| Rod bending | Fish on — rod tip action | GoPro | Must have |
| Fight | Playing the fish, line in water | GoPro / Insta360 | Must have |
| Net/catch | Fish coming into net, close up | Insta360 | Must have |
| Fish reveal | Fish held up or in net — hero shot | Insta360 / GoPro | Must have |
| Release | Fish going back — underwater if possible | Insta360 | Must have |
| Underwater | Fish approaching bait, swimming away after release | Insta360 | Nice to have |
| Bite alarm | Close up of alarm, lights at night | GoPro | Nice to have |
| Bivvy/camp | Tent setup, bankside camp atmosphere | Insta360 / GoPro | Nice to have |
| Bankside life | Eating, resting, waiting — human moment | Insta360 | Nice to have |
| Golden hour | Sunset or sunrise over water | DJI / Insta360 | Nice to have |
| Night atmosphere | Dark bankside, alarm lights, torch | GoPro | Nice to have |
| Detail | Bait, tackle, knot tying close up | GoPro | Nice to have |
| Transition | Walking to swim, driving, arriving | Insta360 | Nice to have |
| Drone wide | Aerial view of location | DJI | Nice to have |
| Drone follow | Drone following river or coastline | DJI | Nice to have |

### Travel Trip Presets

| Shot Type | Description | Camera | Priority Default |
|---|---|---|---|
| Establishing | Wide location view — where are we | DJI / Insta360 | Must have |
| Activity | What you are doing — walking, exploring | Insta360 | Must have |
| Human moment | Reaction, laugh, candid — GF, people | Insta360 | Must have |
| Detail | Signs, objects, interesting close ups | GoPro / Insta360 | Nice to have |
| Driving | Car window view, road ahead | Insta360 | Nice to have |
| Golden hour | Sunset at location | DJI / Insta360 | Nice to have |
| Transition | Walking away, leaving, getting in car | Insta360 | Nice to have |
| Drone wide | Aerial view of location | DJI | Nice to have |

---

## MVP Scope — What We Are NOT Building Yet

- Video thumbnail preview (no videos stored in app)
- Automatic folder scanner (manual clip entry only for MVP)
- Authentication (single user, localhost only)
- Mobile support (desktop only for now)
- Cloud sync or hosting

---

## Environment Setup

```bash
# 1. Create project
npx create-next-app@latest fishing-planner --typescript --tailwind --app

# 2. Install Prisma
npm install prisma @prisma/client
npx prisma init

# 3. Set DATABASE_URL in .env
DATABASE_URL="file:./dev.db"

# 4. After writing schema.prisma
npx prisma migrate dev --name init
npx prisma generate

# 5. Run app
npm run dev
```

---

## Build Order (Recommended)

1. Database schema + Prisma setup
2. Session list page (home)
3. Create session form
4. Shot planner — add/view/delete shots
5. Export checklist feature
6. Clip logger — add/view/delete clips
7. Link clips to planned shots
8. Stats summary
9. Export edit plan feature
10. Polish UI

---

*Built for: cinematic fishing and nature video production*
*Goal: gradually improve shot planning and editing workflow*
