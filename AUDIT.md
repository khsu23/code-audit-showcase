# Security & Performance Audit

## Issue 1: Credential Vulnerabilities

### 1a. Password Storage (CRITICAL)
**Vulnerability:** Passwords hashed with SHA-256 + static salt `"salt"`.
**Impact:** Identical passwords produce identical hashes. Attacker with DB access can use rainbow tables or bulk-crack all passwords instantly. No per-user salt means one precomputed table cracks every account.
**Fix:** Replaced with bcrypt (cost factor 12) in `utils.ts`. Backwards-compatible: legacy SHA-256 hashes still verify on login, then transparently re-hashed to bcrypt (`auth.service.ts`).
**Before:** `createHash("sha256").update(password + "salt")`
**After:** `bcrypt.hash(password, 12)` with legacy fallback

### 1b. Hardcoded JWT Secret (CRITICAL)
**Vulnerability:** `JWT_SECRET` fell back to a hardcoded string in source code.
**Impact:** Anyone reading the source (public repo, leaked code) can forge valid session tokens and impersonate any user including admins.
**Fix:** `auth.ts` now throws at startup if `GRPC_JWT_SECRET` env var is not set. No hardcoded fallback.

---

## Issue 2: N+1 Query Problem

### Anti-pattern identified
Every feed/profile/bookmarks response called `getPostCounts(postId)` once **per post**, issuing 2-3 SQL queries per post. For 10 posts = 20-30 queries. At scale this destroys the database.

### Before (query counts)
| Page | Posts | Queries |
|------|-------|---------|
| Home feed (10 posts) | 10 | 1 + 10×3 = 31 |
| User profile (10 posts) | 10 | 1 + 10×3 = 31 |
| Bookmarks (10 posts) | 10 | 1 + 10×4 = 41 |

### After (query counts)
| Page | Posts | Queries |
|------|-------|---------|
| Home feed (10 posts) | 10 | 3 total |
| User profile (10 posts) | 10 | 3 total |
| Bookmarks (10 posts) | 10 | 4 total |

### Fix
`getPostCountsBatch(postIds, userId)` in `feed.service.ts` — fetches counts for all posts in 2-3 queries using `inArray` + `GROUP BY`. Reused across `feed.service.ts`, `posts.service.ts`, `bookmarks.service.ts`.
