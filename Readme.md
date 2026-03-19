# WorkWall Backend API

> Digital perimeter for remote workers — backend service

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js 20 + TypeScript |
| Framework | Express 4 |
| Database | PostgreSQL 16 |
| Cache / Realtime | Redis 7 + Socket.io |
| Auth | JWT (access + refresh tokens) |
| AI | OpenAI API (urgency classification + brief gen) |
| TTS | ElevenLabs (audio brief) |
| Queue | Bull (background jobs) |
| Hosting | AWS ECS + RDS |

## Project Structure

```
workwall-backend/
├── src/
│   ├── config/
│   │   ├── database.ts       # PostgreSQL pool + helpers
│   │   ├── redis.ts          # Redis client + cache helpers
│   │   └── logger.ts         # Winston logger
│   │
│   ├── controllers/          # Route handlers (thin — call services)
│   │   ├── auth.controller.ts
│   │   ├── user.controller.ts
│   │   ├── schedule.controller.ts
│   │   ├── perimeter.controller.ts
│   │   ├── integration.controller.ts
│   │   └── brief.controller.ts
│   │
│   ├── middleware/
│   │   ├── auth.ts           # JWT authentication + plan guard
│   │   ├── validate.ts       # Zod request validation
│   │   └── rateLimiter.ts    # Per-route rate limiting
│   │
│   ├── models/               # DB query functions (no ORM)
│   │   ├── user.model.ts
│   │   ├── device.model.ts
│   │   ├── schedule.model.ts
│   │   ├── perimeter.model.ts
│   │   ├── integration.model.ts
│   │   ├── message.model.ts
│   │   └── brief.model.ts
│   │
│   ├── routes/               # Express routers
│   │   ├── auth.routes.ts
│   │   ├── user.routes.ts
│   │   ├── schedule.routes.ts
│   │   ├── perimeter.routes.ts
│   │   ├── integration.routes.ts
│   │   └── brief.routes.ts
│   │
│   ├── services/             # Business logic (thick — do the work)
│   │   ├── auth.service.ts
│   │   ├── perimeter.service.ts
│   │   ├── urgency.service.ts    # AI-powered urgency scoring
│   │   ├── brief.service.ts      # Brief generation + TTS
│   │   ├── slack.service.ts
│   │   ├── gmail.service.ts
│   │   └── sync.service.ts       # Cross-device sync via Socket.io
│   │
│   ├── jobs/                 # Bull background jobs
│   │   ├── brief.job.ts      # Morning brief generation (cron)
│   │   ├── perimeter.job.ts  # Schedule-based activation
│   │   └── message.job.ts    # Message ingestion
│   │
│   ├── utils/
│   │   ├── errors.ts         # AppError class + asyncHandler
│   │   └── response.ts       # Standardised API responses
│   │
│   ├── types/
│   │   └── index.ts          # All domain types
│   │
│   ├── app.ts                # Express app factory
│   └── index.ts              # Server entry point + bootstrap
│
├── tests/
│   ├── unit/                 # Service + utility tests
│   └── integration/          # API endpoint tests
│
├── scripts/
│   ├── 001_initial_schema.sql  # Database migrations
│   └── seed.ts                 # Dev seed data
│
├── docker-compose.dev.yml    # Local Postgres + Redis
├── .env.example              # Environment template
├── tsconfig.json
├── jest.config.js
└── package.json
```

## Quick Start

### 1. Prerequisites
- Node.js 20+
- Docker + Docker Compose

### 2. Install dependencies
```bash
npm install
```

### 3. Set up environment
```bash
cp .env.example .env
# Edit .env — fill in JWT_SECRET at minimum
```

### 4. Start database + Redis
```bash
docker-compose -f docker-compose.dev.yml up -d
# This also runs the SQL migration automatically
```

### 5. Start dev server
```bash
npm run dev
```

### 6. Verify
```bash
curl http://localhost:3000/health
# → { "status": "ok", "service": "workwall-api", ... }

curl http://localhost:3000/api/v1
# → { "success": true, "message": "WorkWall API is running" }
```

## API Routes (planned)

| Method | Path | Description |
|---|---|---|
| POST | /api/v1/auth/register | Create account |
| POST | /api/v1/auth/login | Get tokens |
| POST | /api/v1/auth/refresh | Refresh access token |
| GET | /api/v1/users/me | Current user |
| GET | /api/v1/schedules | List schedules |
| POST | /api/v1/schedules | Create schedule |
| GET | /api/v1/perimeter | Current state |
| POST | /api/v1/perimeter/activate | Lock perimeter |
| POST | /api/v1/perimeter/deactivate | Unlock perimeter |
| POST | /api/v1/perimeter/override | Break-glass override |
| GET | /api/v1/integrations | Connected integrations |
| POST | /api/v1/integrations/slack | Connect Slack |
| GET | /api/v1/briefs | Brief history |
| GET | /api/v1/briefs/latest | Latest brief |

## Next Steps (build order)

1. `src/models/user.model.ts` — DB queries for users
2. `src/services/auth.service.ts` — register, login, token logic
3. `src/controllers/auth.controller.ts` — route handlers
4. `src/routes/auth.routes.ts` — wire to Express
5. Mount in `src/app.ts`
6. Write tests in `tests/integration/auth.test.ts`

## Environment Variables

See `.env.example` for full reference with comments.
Minimum required for local dev:
- `DB_*` — or use the docker-compose defaults
- `JWT_SECRET` — any random 32+ char string
- `REDIS_URL` — `redis://localhost:6379` by default
