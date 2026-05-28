# Developer Setup

## Prerequisites
- Node.js v22+ (`node --version`)
- pnpm (`npm install -g pnpm`)
- Git

## Quick Start
```bash
git clone <repo-url>
cd chirp
pnpm install
pnpm run proto:generate
pnpm run db:generate
pnpm run db:migrate
pnpm run db:seed
cp apps/api/.env.example apps/api/.env  # add GRPC_JWT_SECRET
pnpm run dev
```

## Environment Variables
| Variable | Required | Description |
|----------|----------|-------------|
| `GRPC_JWT_SECRET` | Yes | JWT signing secret (min 32 chars). Generate: `openssl rand -hex 32` |

## Services
| Service | URL |
|---------|-----|
| User App | http://localhost:3000 |
| Admin App | http://localhost:3002 |
| API | http://localhost:3001 |

## Test Accounts
- `alice@test.com` / `password123`
- `admin@chirp.test` / `admin123`

## Common Commands
```bash
pnpm dev          # start all services
pnpm test         # run all unit tests
pnpm typecheck    # type check all packages
pnpm lint         # lint all packages
pnpm db:seed      # reset and seed database
```

## Reset Environment
```bash
pnpm clean
rm -f chirp.db chirp.db-shm chirp.db-wal
pnpm install && pnpm proto:generate && pnpm db:migrate && pnpm db:seed
```
