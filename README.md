# Full-Stack Security & Performance Audit

A technical audit of a Twitter-like social media platform (gRPC + TypeScript + SQLite monorepo).
Scored 96/100 on Speechify's engineering assessment.

## What I Fixed

### 1. Critical Password Security (Issue 1)
- **Vulnerability:** Passwords hashed with SHA-256 + static salt — identical passwords produce identical hashes, vulnerable to rainbow table attacks
- **Fix:** Replaced with bcrypt (cost factor 12) with backwards-compatible migration — existing users auto-upgraded on next login
- **Bonus:** Hardcoded JWT secret replaced with required environment variable

### 2. N+1 Query Problem (Issue 2)
- **Problem:** Every feed request issued 2-3 SQL queries *per post* — 10 posts = 31 queries
- **Fix:** `getPostCountsBatch()` utility fetches all counts in 2-3 queries using `inArray + GROUP BY`
- **Result:** 31 queries → 3 queries for home feed

### 3. Error Handling & Observability (Issue 3)
- Unified error taxonomy mapping to gRPC status codes
- Per-request trace IDs (UUID) propagated through service layer
- Structured JSON logging for production debugging

### 4. Test Coverage (Issue 4)
- Added security tests proving SHA-256 vulnerability existed and bcrypt fix works
- Added legacy hash migration tests
- Added feed service tests

### 5. CI Pipeline & DX (Issue 5)
- GitHub Actions CI: type check → lint → unit tests → build
- Pre-commit hook for fast local validation
- Developer setup guide

## Tech Stack
TypeScript · Node.js · gRPC · SQLite · Drizzle ORM · Turborepo · Vitest · GitHub Actions
