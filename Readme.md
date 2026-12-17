# CloudShary — Full-Stack Architecture & File-by-File Deep Dive

> **CloudShary** is a full-stack secure cloud file storage, folder organization, and controlled file-sharing platform built with **Next.js (App Router)**, **Express + TypeScript**, **PostgreSQL + Prisma**, **Redis + BullMQ**, **Supabase Storage**, and **Resend**.

This README is both a **project guide** and an **exhaustive file-by-file engineering audit** of the entire repository. Every file in the codebase is documented from two perspectives:
1. **Product Perspective** — why the file exists, what user/business capability it delivers, and how it fits into the product.
2. **Low-Level Engineering Perspective** — exact functions, data models, protocols, problems already solved, bugs/limitations found in the current code, and concrete solutions.

---

## Table of Contents

1. [Product Overview & Core Capabilities](#1-product-overview--core-capabilities)
2. [System Architecture & Tech Stack](#2-system-architecture--tech-stack)
3. [Database Schema & Data Model](#3-database-schema--data-model)
4. [Complete API Stack Reference](#4-complete-api-stack-reference)
5. [Engineering Audit: Problems Solved vs. Open Bugs & Solutions](#5-engineering-audit-problems-solved-vs-open-bugs--solutions)
6. [Getting Started (Local Development & Deployment)](#6-getting-started-local-development--deployment)
7. [File-by-File Deep Dive](#7-file-by-file-deep-dive)
   - [7.1 Root Configuration, Docs & Assets](#71-root-configuration-docs--assets)
   - [7.2 Backend Configuration, Prisma & Infrastructure (`backend/`)](#72-backend-configuration-prisma--infrastructure-backend)
   - [7.3 Backend Routes (`backend/src/routes/`)](#73-backend-routes-backendsrcroutes)
   - [7.4 Backend Controllers (`backend/src/controller/`)](#74-backend-controllers-backendsrccontroller)
   - [7.5 Backend Queues, Workers, Middleware, Templates & Utils](#75-backend-queues-workers-middleware-templates--utils)
   - [7.6 Frontend Configuration & Core Libraries (`frontend/` & `frontend/lib/`)](#76-frontend-configuration--core-libraries-frontend--frontendlib)
   - [7.7 Frontend App Router Pages (`frontend/app/`)](#77-frontend-app-router-pages-frontendapp)
   - [7.8 Frontend Feature Components (`frontend/components/`)](#78-frontend-feature-components-frontendcomponents)
   - [7.9 Frontend UI Primitives & Public Assets (`frontend/components/ui/` & `frontend/public/`)](#79-frontend-ui-primitives--public-assets-frontendcomponentsui--frontendpublic)

---

## 1. Product Overview & Core Capabilities

From a product standpoint, CloudShary bridges the gap between simple ephemeral transfer tools (like WeTransfer) and full enterprise cloud drives (like Google Drive), focusing on **security, resumability, and controlled access**:

- **Verified Authentication & Session Continuity**: Users register with email verification, log in with JWT access tokens + `httpOnly` refresh cookies (silently rotated on `401`), reset forgotten passwords via expiring SHA-256 tokens, and can self-delete accounts.
- **Resilient File Uploads**: Supports both single-request uploads (≤50 MB) and **chunked, resumable 10 MB-part uploads** backed by browser IndexedDB (`uploadSessionStore.ts`) + server-side Redis hashes (`uploadChunkedController.ts`).
- **Storage Efficiency via Deduplication**: Computes SHA-256 `contentHash` per user before uploading to Supabase Storage; duplicate uploads reuse the existing `storageKey`.
- **Nested Folder Workspace**: Users organize files in arbitrarily nested folders with breadcrumb navigation and HTML5 drag-and-drop moving.
- **Controlled Sharing (2 Modes)**:
  - **Link Sharing (`ShareLink`)**: Public or private tokenized URLs (`nanoid(12)`) with optional bcrypt password protection, expiration timestamp, download count cap, email notifications, and one-click revocation.
  - **People Sharing (`FileAccessGrant`)**: Direct user-to-user sharing by email with `VIEW`, `DOWNLOAD`, or `EDIT` permission levels.
- **Asynchronous Background Pipelines**: Transactional emails, image thumbnail resizing (`sharp`), link auto-expiration, expiry reminders, and retention cleanup run off the request path via BullMQ + Redis.
- **Admin Governance**: User directory with per-user storage aggregation, platform totals, role promotion/demotion (`USER`/`ADMIN`), account suspension, and cascading user removal.

### Product Screenshots (Existing Assets)
- **Landing Page**: `./assets/image-3.png`
- **Login Page**: `./assets/image-2.png`
- **Dashboard**: `./image.png`
- **Share Links**: `./assets/image-1.png`

---

## 2. System Architecture & Tech Stack

| Layer | Technology | Role in CloudShary |
|---|---|---|
| Frontend | Next.js `16.2.12` (App Router), React `19.2.4`, TypeScript `5`, Tailwind CSS v4, shadcn (`base-nova` / `@base-ui/react`), Lucide, Sonner | Client SPA/App Router UI, IndexedDB upload tracking, token refresh wrapper |
| Backend API | Node.js, Express `5.2.1`, TypeScript `5.9.3`, `tsx` | REST API, JWT auth, RBAC, Multer upload handling, chunk assembly |
| Database | PostgreSQL `16`, Prisma ORM `6.19.3` | Relational metadata (`User`, `Folder`, `File`, `ShareLink`, `FileAccessGrant`, `AuditLog`) |
| Object Storage | Supabase Storage (`@supabase/supabase-js` `2.111.0`) | Durable blob storage for originals and generated `thumbnails/` via 5-minute signed URLs |
| Cache & Queue | Redis `7` (`ioredis` `6.0.0`), BullMQ `6.0.6` | Chunked upload session state + async queues (`email`, `cleanup`, `thumbnail`) |
| Media & Email | `sharp` `0.35.3`, `resend` `6.18.1` | 300×300 JPEG thumbnail generation and transactional HTML emails |
| Security | `bcrypt`, `jsonwebtoken`, `helmet`, `cors`, `express-rate-limit`, `nanoid` | Password hashing (12 rounds), JWT signing, security headers, CORS, brute-force protection |
| Local Infra / Deploy | Docker Compose (Postgres + Redis), Vercel (frontend), Render (backend + PG + Key Value) | Reproducible local services and split cloud deployment |

```mermaid
flowchart TD
    Browser["Next.js Frontend (Vercel / :3000)"] -->|HTTPS + Bearer JWT + httpOnly Cookie| API["Express 5 API (Render / :7000)"]
    API -->|Prisma ORM| PG[("PostgreSQL 16")]
    API -->|Chunk state + BullMQ| Redis[("Redis 7")]
    API -->|Server upload & 5m signed URLs| Supa[("Supabase Storage Bucket")]
    Browser -->|Direct binary download via Signed URL| Supa

    subgraph Workers["In-Process BullMQ Workers"]
        EW["emailWorker"] -->|Resend SDK| Resend["Resend Email API"]
        TW["thumbnailWorker"] -->|Download -> sharp 300x300 JPEG -> Upload| Supa
        TW -->|Update thumbnailKey| PG
        CW["cleanupWorker (Scheduler)"] -->|Expire links / Reminders / Purge| PG
        CW -->|Enqueue reminder| Redis
    end

    Redis --> Workers
```

### Chunked & Resumable Upload Protocol

```mermaid
sequenceDiagram
    participant UI as FileDropzone + chunkedUpload.ts
    participant IDB as Browser IndexedDB
    participant API as Express (uploadChunkedController)
    participant R as Redis (24h TTL)
    participant Disk as backend/tmp-uploads/
    participant Supa as Supabase Storage

    UI->>IDB: getUploadSession(name-size-lastModified)
    alt Existing session found
        UI->>API: GET /files/upload/status/:uploadId
        API->>R: HGETALL upload:uploadId
        API-->>UI: { receivedChunks, totalChunks }
    else New upload
        UI->>API: POST /files/upload/init
        API->>Disk: writeFile(tmp-uploads/uploadId, "")
        API->>R: HSET upload:uploadId + EXPIRE 86400
        API-->>UI: { uploadId }
        UI->>IDB: saveUploadSession(fingerprint, uploadId)
    end
    loop For chunk i = startChunk .. totalChunks - 1 (10 MB slices)
        UI->>API: POST /files/upload/chunk/:uploadId (multipart chunk + retries)
        API->>Disk: appendFile(tempFilePath, chunk.buffer)
        API->>R: HINCRBY receivedChunks 1
        API-->>UI: { receivedChunks, totalChunks }
    end
    UI->>API: POST /files/upload/complete/:uploadId
    API->>Disk: Compute SHA-256 contentHash
    API->>API: Check Prisma for duplicate (ownerId, contentHash)
    alt Not duplicate
        API->>Supa: Upload fs.createReadStream(tempFilePath)
    end
    API->>Disk: unlink(tempFilePath)
    API->>R: DEL upload:uploadId
    API->>PG: prisma.file.create(...)
    API-->>UI: { file, deduplicated }
    UI->>IDB: deleteUploadSession(fingerprint)
```

---

## 3. Database Schema & Data Model

Defined in [`backend/prisma/schema.prisma`](file:///d:/5. MainProjects/CouldShary/backend/prisma/schema.prisma) and applied via two migrations:
1. `20260805210825_cloud_shary` — initial tables (`User`, `Folder`, `File`, `ShareLink`, `FileAccessGrant`, `AuditLog`), enums (`Role`, `Visibility`, `Permission`), indexes, and foreign keys.
2. `20260807195830_add_user_suspension` — adds `User.suspended` (`Boolean @default(false)`).

| Model | Key Fields | Relations & Indexes | Product Purpose |
|---|---|---|---|
| `User` | `id` (UUID), `email` (unique), `passwordHash`, `name?`, `role` (`USER`\|`ADMIN`), `verified`, `suspended`, `deletedAt?`, `emailVerificationTokenHash?` (unique), `emailVerificationExpiresAt?`, `resetPasswordTokenHash?` (unique), `resetPasswordExpireAt?` | Has many `Folder`, `File`, `ShareLink`, `FileAccessGrant` | Identity, RBAC, verification, password recovery, suspension |
| `Folder` | `id`, `name`, `ownerId`, `parentFolderId?`, `deletedAt?` | Self-relation `"FolderToFolder"` (`ON DELETE SET NULL`), `owner` (`User`), `files` (`File[]`); indexed on `ownerId`, `parentFolderId` | Arbitrarily nested directory tree |
| `File` | `id`, `name`, `size` (`Int`), `mimeType`, `storageKey`, `contentHash` (`VarChar(64)`), `ownerId`, `folderId?`, `thumbnailKey?`, `deletedAt?` | Belongs to `User`, optional `Folder` (`ON DELETE SET NULL`); has `ShareLink[]`, `FileAccessGrant[]`; indexed on `(ownerId, contentHash)` and `folderId` | File metadata, deduplication fingerprint, thumbnail pointer |
| `ShareLink` | `id`, `token` (unique), `fileId`, `visibility` (`PUBLIC`\|`PRIVATE`), `passwordHash?`, `expiresAt?`, `maxDownloads?`, `downloadCount` (`0`), `createdById`, `revokedAt?` | Belongs to `File` & `User`; indexed on `fileId`, `token` | Controlled external sharing links |
| `FileAccessGrant` | `id`, `fileId`, `userId`, `permission` (`VIEW`\|`DOWNLOAD`\|`EDIT`) | Belongs to `File` & `User`; `@@unique([fileId, userId])`, indexed on `userId` | Named-user permissions for private sharing |
| `AuditLog` | `id`, `action`, `userId?`, `targetId?`, `metadata` (`Json?`), `createdAt` | Indexed on `userId` | Schema placeholder for future audit trail (not currently written by any controller) |

---

## 4. Complete API Stack Reference

Base mounting in [`backend/src/server.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/server.ts):

| Method | Full Path | Auth / Limiter | Handler | Status in Current Code |
|---|---|---|---|---|
| `GET` | `/health` | Public | Inline in `server.ts` | Active |
| `GET` | `/me` | `requireAuth` | Inline in `server.ts` | Active |
| `POST` | `/auth/register` | `authLimiter` (10/15m) | `registerController` | Active |
| `POST` | `/auth/login` | `authLimiter` (10/15m) | `loginController` | Active (missing `return` on 400) |
| `POST` | `/auth/forgot-password` | `authLimiter` (10/15m) | `forgotPasswordController` | Active (leaks 404 vs 200) |
| `POST` | `/auth/reset-password` | `authLimiter` (10/15m) | `resetPaaawordController` | Active |
| `DELETE` | `/auth/account` | `requireAuth` | `deleteAccountController` | **Broken** (missing `await` + FK constraint on hard user delete) |
| `POST` | `/auth/verify-email` | Public | `verifyEmailController` | Active |
| `POST` | `/auth/resend-verification` | `authLimiter` (10/15m) | `resendVerificationController` | Active (returns `{ generic }`) |
| `POST` | `/auth/refresh` | `refreshToken` cookie | `refreshTokenController` | Active (missing `suspended` check) |
| `POST` | `/files/upload` | `uploadLimiter`, `requireAuth`, `multer` (50 MB) | `uploadFileController` | Active (missing `return` on Supabase error) |
| `GET` | `/files/:id/download` | `requireAuth` | `downloadFileController` | Active |
| `GET` | `/files/:id/thumbnail` | `requireAuth` | `thumbnailController` | Active (owner-only; ignores `FileAccessGrant`) |
| `DELETE` | `/files/:id` | `uploadLimiter`, `requireAuth` | `deleteFileController` | Active |
| `POST` | `/files/upload/init` | `requireAuth` | `initializeController` | Active |
| `POST` | `/files/upload/chunk/:uploadId` | `requireAuth`, `multer` | `chunkUploadController` | Active (appends blindly; ignores `chunkIndex`) |
| `GET` | `/files/upload/status/:uploadId` | `requireAuth` | `statusController` | Active (missing `ownerId` check) |
| `POST` | `/files/upload/complete/:uploadId` | `requireAuth` | `completeUploadController` | Active (RAM hash; skips `thumbnailQueue`) |
| `POST` | `/folders` | `requireAuth` | `createFolderController` | Active |
| `GET` | `/folders` | `requireAuth` | `listContentController` | Active |
| `GET` | `/folders/:id/breadcrumbs` | `requireAuth` | `breadcrumbController` | Active |
| `PATCH` | `/folders/:id` | `requireAuth` | `renameController` | Active |
| `PATCH` | `/folders/:id/move` | `requireAuth` | `moveFolderController` | Active |
| `PATCH` | `/folders/files/:id/move` | `requireAuth` | `moveFileController` | Active |
| `DELETE` | `/folders/:id` | `requireAuth` | `deleteFolderController` | **Buggy** (hard-deletes `Folder`) |
| `POST` | `/files/:fileId/share` | `requireAuth` | `createLinkController` | Active |
| `GET` | `/files/:fileId/share` | `requireAuth` | `listFileLinkController` | Active |
| `DELETE` | `/share/:id` | `requireAuth` | `revokeController` | Active |
| `GET` | `/share/:token` | `passwordAttemptLimiter` | `shareLinkMetadate` | Active (rate-limits metadata GET; ignores `PRIVATE`) |
| `POST` | `/share/:token/download` | `passwordAttemptLimiter` | `passwordDownloadLinkController` | Active (non-atomic downloadCount) |
| `GET` | `/share-links` | `requireAuth` | `shareLinksController` | **Buggy** (`req.params.page`, `"limit_reahced"`, `"Visibility"`) |
| `POST` | `/files/:fileId/access` | `requireAuth` | `accessController` | Active |
| `DELETE` | `/files/:fileId/access/:userId` | `requireAuth` | `deleteAccessController` | Active |
| `GET` | `/files/:fileId/access` | — | — | **Missing** (called by `ShareModal.tsx`!) |
| `GET` | `/admin/users`, `/admin/stats`, `PATCH /admin/users/:id/role`, `PATCH /admin/users/:id/suspend`, `DELETE /admin/users/:id` | `requireAuth`, `requireRole("ADMIN")` | Defined in `routes/admin.ts` (and duplicated in `adminController.ts`) | **Unmounted** in `server.ts` (returns `404`) |
| `GET` | `/admin/queues` | — | Bull Board | **Commented out** in `server.ts` |

---

## 5. Engineering Audit: Problems Solved vs. Open Bugs & Solutions

### Problems Already Solved Well in the Codebase
1. **Storage Cost & Bandwidth Deduplication**: Both `uploadFileController.ts` and `uploadChunkedController.ts` compute a SHA-256 `contentHash` *before* writing to Supabase Storage, reusing `existing.storageKey` per owner.
2. **Concurrent Refresh-Token Race Prevention**: `frontend/lib/api.ts` stores an in-flight `refreshPromise` singleton so 5 parallel `401` responses trigger only 1 `POST /auth/refresh` call (which also rotates the `httpOnly` cookie).
3. **Browser-Crash-Resilient Uploads**: `uploadSessionStore.ts` persists `{ fingerprint, uploadId }` in IndexedDB so refreshing mid-upload queries `/files/upload/status/:uploadId` and resumes from `receivedChunks`.
4. **Cycle-Safe Nested Folder Moves**: `moveFolderController` walks upward from `newParentFolderId` to root to block moving a folder into itself or any descendant.
5. **High-Entropy Token Lookup Security**: Verification and password-reset tokens are 32 random bytes stored as SHA-256 hashes in Postgres for constant-index lookup without exposing raw tokens if the DB leaks.
6. **Direct-to-Storage Downloads**: File downloads never proxy bytes through Node.js; Supabase issues 5-minute signed URLs.

### Critical & High-Impact Problems Found (With Solutions)

| Severity | File(s) | Problem Observed in Code | Concrete Solution |
|---|---|---|---|
| **Critical** | [`authController.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/controller/authController.ts#L290-L337) | 1. `!(verifyPassword(password, user.passwordHash))` omits `await` — a Promise is truthy, so **any password deletes the account**.<br>2. Missing `return` on line 291.<br>3. `prisma.user.delete` fails with FK violation `P2003` if the user owns files/folders/links (`ON DELETE RESTRICT`). | Add `await` + `return` on line 290–291; soft-delete the user (`deletedAt: now`, anonymize email/tokens) or wrap permanent cascade in `prisma.$transaction` deleting grants, links, files, and folders first. |
| **Critical** | [`server.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/server.ts#L52-L58), [`admin.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/routes/admin.ts) | `adminRoutes` is **never imported or mounted** in `server.ts`. Every admin UI call (`/admin/users`, `/admin/stats`) returns `404`. | Import `adminRoutes` in `server.ts`, mount `app.use("/admin", adminRoutes)`, and wire `routes/admin.ts` to `adminController.ts` (eliminating duplicate logic). |
| **Critical** | [`fileAccess.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/routes/fileAccess.ts), [`ShareModal.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/components/ShareModal.tsx#L228) | `ShareModal.tsx` calls `GET /files/:fileId/access` to display existing people grants, but no `GET` route or controller exists. | Add `listAccessController` (`prisma.fileAccessGrant.findMany({ where: { fileId }, include: { user: { select: { id: true, email: true } } } })`) and mount `router.get("/files/:fileId/access", requireAuth, listAccessController)`. |
| **High** | [`FilePreviewDialog.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/components/FilePreviewDialog.tsx#L48-L54), [`DashboardContent.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/dashboard/DashboardContent.tsx#L377-L389) | `DashboardContent` conditionally mounts `<FilePreviewDialog open={!!previewFile} />`. `loadPreview()` is only called in `onOpenChange`, which does **not** fire on initial mount with `open={true}`, so previews never load. | Add `useEffect(() => { if (open && fileId) { setUrl(null); loadPreview(); } }, [open, fileId]);`. |
| **High** | [`authController.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/controller/authController.ts#L111-L115), [`uploadFileController.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/controller/uploadFileController.ts#L81-L86) | Missing `return` after `res.status(400/500).json(...)` causes execution to continue and crash with `ERR_HTTP_HEADERS_SENT`. | Prefix both error responses with `return`. |
| **High** | [`folderController.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/controller/folderController.ts#L363-L367) | `softDeleteFolderRecursive` hard-deletes the `Folder` (`prisma.folder.delete`) instead of soft-deleting (`deletedAt: now`), inconsistent with soft-delete retention and `File.folderId`. | Replace `prisma.folder.delete` with `prisma.folder.update({ where: { id: folderId }, data: { deletedAt: now } })`. |
| **High** | [`uploadChunkedController.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/controller/uploadChunkedController.ts#L96-L153) | 1. `completeUploadController` loads the whole temp file into RAM (`readFile`) to hash it (OOM risk on large files).<br>2. Ignores `chunkIndex`; retrying a chunk appends duplicate bytes and corrupts the file.<br>3. Never enqueues `thumbnailQueue` for images.<br>4. `statusController` lacks `ownerId` check. | 1. Stream-hash with `fs.createReadStream` piped into `crypto.createHash("sha256")`.<br>2. Store each chunk as `${uploadId}.${chunkIndex}` or enforce `Number(chunkIndex) === Number(session.receivedChunks)` before appending.<br>3. Enqueue `thumbnailQueue` on completion.<br>4. Verify `session.ownerId === req.user!.userId` in `statusController`. |
| **High** | [`sharLinksController.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/controller/sharLinksController.ts#L272-L307) | 1. Reads `req.params.page` instead of `req.query.page` (pagination stuck on page 1).<br>2. Typo `"limit_reahced"` vs frontend `"limit_reached"` and `"Visibility"` vs `"visibility"`.<br>3. Non-atomic `downloadCount` increment allows exceeding `maxDownloads` under concurrency.<br>4. `PRIVATE` visibility is never enforced on `GET /share/:token` or `POST /share/:token/download`. | Use `req.query.page`; fix spelling/casing; use atomic `prisma.shareLink.updateMany({ where: { id, OR: [{ maxDownloads: null }, { downloadCount: { lt: link.maxDownloads } }] }, ... })` or transaction; require `req.user` + `FileAccessGrant`/owner when `visibility === "PRIVATE"`. |
| **High** | [`cleanupWorkers.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/workers/cleanupWorkers.ts#L22-L59) | 1. `purge-soft-deleted-files` only logs without deleting from Supabase or DB (and needs ref-count check on `storageKey` so deduplicated files aren't broken!).<br>2. `send-expiry-reminders` has no `reminderSentAt` guard, so it emails creators **every hour for 24 hours**. | Check `count({ where: { storageKey, deletedAt: null } }) === 0` before deleting from Supabase, then delete DB row; add `reminderSentAt` column (or Redis key `reminder:${link.id}`) so reminders send once. |
| **Medium** | [`redis.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/redis.ts#L10), [`files.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/routes/files.ts#L20), [`DockerFile`](file:///d:/5. MainProjects/CouldShary/backend/DockerFile) | 1. `Math.min(times * 200 * 1000)` has 1 arg (200s wait).<br>2. `windowMs: 60 * 100` is 6 seconds, not 1 minute.<br>3. `backend/DockerFile` runs `RUN npm run dev` instead of `npm ci && npm run build`. | Fix `Math.min(times * 200, 3000)`; fix `windowMs: 60 * 1000`; fix `DockerFile` to `RUN npm ci && npm run build`. |
| **Medium** | [`authController.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/controller/authController.ts#L82-L428), [`server.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/server.ts#L44-L47) | Cross-domain Vercel → Render deployment blocks `sameSite: "lax"` refresh cookies, and `express-rate-limit` behind Render proxy requires `app.set("trust proxy", 1)`. | Set `app.set("trust proxy", 1)` and `sameSite: process.env.NODE_ENV === "production" ? "none" : "lax"` with `secure: process.env.NODE_ENV === "production"`. |

---

## 6. Getting Started (Local Development & Deployment)

### Prerequisites
- Node.js 20+
- Docker Desktop (for local Postgres 16 + Redis 7)
- Supabase project (Storage bucket) + Resend account (API key + verified sender)

### 1. Install Dependencies
```bash
cd backend && npm install
cd ../frontend && npm install
```

### 2. Start Local Postgres & Redis
```bash
docker compose up -d
docker compose ps
```

### 3. Configure Environment Variables
Create `backend/.env` (note: `backend/.env.example` currently contains legacy MinIO/S3 keys; see Section 7.2 for the exact vars the code reads):
```env
PORT=7000
NODE_ENV=development
DATABASE_URL=postgresql://postgres:admin@localhost:5432/CloudShary
REDIS_URL=redis://localhost:6379
FRONTEND_URL=http://localhost:3000

JWT_ACCESS_SECRET=<64-byte-hex>
JWT_REFRESH_SECRET=<64-byte-hex>
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

SUPABASE_URL=https://<project>.supabase.co
SUPABASE_SERVICE_ROLE_KEY=<service-role-key>
SUPABASE_STORAGE_BUCKET=<bucket-name>

RESEND_API_KEY=<resend-key>
EMAIL_FROM=<sender-email>
```
Create `frontend/.env.local`:
```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:7000
```

### 4. Migrate & Run
```bash
cd backend
npx prisma migrate dev
npm run dev
```
In a second terminal:
```bash
cd frontend
npm run dev
```
Open `http://localhost:3000`.

---

## 7. File-by-File Deep Dive

Every non-generated file in the repository is documented below. (`node_modules/`, `.next/`, `.git/`, and `package-lock.json` are excluded as generated dependency/build artifacts.)

---

### 7.1 Root Configuration, Docs & Assets

#### [`docker-compose.yaml`](file:///d:/5. MainProjects/CouldShary/docker-compose.yaml)
- **Product Perspective**: Enables zero-friction local onboarding by spinning up PostgreSQL and Redis in one command without installing database daemons on the host OS.
- **Low-Level Implementation**: Defines Compose v3.9 services `postgres` (`postgres:16`, container `filesharing_postgres`, default DB `CloudShary`, port `5432`, `pg_isready` healthcheck, volume `postgres_data`) and `redis` (`redis:7`, container `filesharing_redis`, port `6379`, `redis-cli ping` healthcheck, volume `redis_data`).
- **Solved**: Persistent named volumes across container restarts and explicit healthchecks.
- **Problems & Solutions**: `redis` has no password or `appendonly yes` persistence flag by default; for parity with production Redis, consider adding `--appendonly yes`.

#### [`Readme.md`](file:///d:/5. MainProjects/CouldShary/Readme.md)
- **Product Perspective**: Primary entry point for developers, contributors, and recruiters evaluating the project.
- **Low-Level Implementation**: Now houses this complete architectural & file-by-file deep-dive reference.
- **Problems Fixed**: Previous `Readme.md` referenced `http://localhost:4000`, `prisma db seed` (no `prisma/seed.ts` exists in the repo), and `.env.local.example` (actual file is `frontend/.env.example`).

#### [`Implementation.md`](file:///d:/5. MainProjects/CouldShary/Implementation.md)
- **Product Perspective**: Technical design doc summarizing architecture, Prisma schema, REST API, BullMQ jobs, and Vercel/Render deployment notes.
- **Low-Level Implementation**: Markdown reference (193 lines).
- **Problems & Solutions**: Documents several endpoints/behaviors that diverge from actual code (`GET /files/:fileId/access`, `GET /users/me/storage`, `/admin/queues`, "No Terms/Privacy pages", "never hard DELETE"). Should be synced after fixing the routes.

#### [`Flow_Diagrams.md`](file:///d:/5. MainProjects/CouldShary/Flow_Diagrams.md)
- **Product Perspective**: Visualizes architecture, async workers, and user upload-to-download journey for quick stakeholder understanding.
- **Low-Level Implementation**: 3 Mermaid `flowchart TD` diagrams.
- **Problems & Solutions**: Refers to the older working name "SecureShare" instead of "CloudShary".

#### [`ProjectGuide.md`](file:///d:/5. MainProjects/CouldShary/ProjectGuide.md)
- **Product Perspective**: Original phased learning/build roadmap (Phase 0–10+) used to architect the project incrementally.
- **Low-Level Implementation**: Markdown guide (209 lines) originally drafted for a MinIO + AWS SDK v3 monorepo (`apps/web`, `apps/api`).
- **Problems & Solutions**: Historical planning doc; actual implementation diverged to `backend/` + `frontend/` using Supabase Storage instead of MinIO/S3.

#### [`API_Tesing_Guide1.md`](file:///d:/5. MainProjects/CouldShary/API_Tesing_Guide1.md), [`API_Testing_Guide2.md`](file:///d:/5. MainProjects/CouldShary/API_Testing_Guide2.md), [`API_Testing_Guide3.md`](file:///d:/5. MainProjects/CouldShary/API_Testing_Guide3.md), [`API_Testing_Guide4.md`](file:///d:/5. MainProjects/CouldShary/API_Testing_Guide4.md)
- **Product Perspective**: Manual QA playbooks for verifying each development phase using `curl` and Postman before frontend integration.
- **Low-Level Implementation**: Step-by-step `curl` commands covering Phases 1–3 (health, auth), Phases 4–6 (uploads, chunked uploads, folders), Phase 7 (share links), and Phases 8–9 (BullMQ queues, Bull Board, Resend emails).
- **Problems & Solutions**: Uses port `4000` (while `server.ts` defaults to `7000`) and tests `/admin/queues` which is currently commented out in `server.ts`.

#### [`CloudShary.postman_collection.json`](file:///d:/5. MainProjects/CouldShary/CloudShary.postman_collection.json)
- **Product Perspective**: Shareable Postman v2.1 API collection for interactive endpoint testing.
- **Low-Level Implementation**: 1,394-line JSON collection targeting `http://localhost:7000/...` endpoints.
- **Problems & Solutions**: Contains sample/placeholder request payloads and token variables (`{{supabase_service_role_api_key_1604}}` in the register auth header where no bearer token is needed); clean up auth headers on public routes.

#### [`Conversation.md`](file:///d:/5. MainProjects/CouldShary/Conversation.md)
- **Product Perspective**: Archived full AI-assisted build log (4,946 lines) recording design evolution from initial prompt through implementation.
- **Low-Level Implementation**: Plain Markdown transcript.
- **Problems & Solutions**: Large (230 KB) doc in repo root; consider moving to `docs/` or `.gitignore` if keeping repo slim.

#### [`image.png`](file:///d:/5. MainProjects/CouldShary/image.png), [`assets/image-1.png`](file:///d:/5. MainProjects/CouldShary/assets/image-1.png), [`assets/image-2.png`](file:///d:/5. MainProjects/CouldShary/assets/image-2.png), [`assets/image-3.png`](file:///d:/5. MainProjects/CouldShary/assets/image-3.png)
- **Product Perspective**: Visual UI screenshots embedded in documentation (Dashboard, Share Links, Login, Landing).
- **Low-Level Implementation**: Static PNG assets. Note `Readme.md` previously referenced `./assets/image.png` while the file is actually at `./image.png` in the root.

---

### 7.2 Backend Configuration, Prisma & Infrastructure (`backend/`)

#### [`backend/package.json`](file:///d:/5. MainProjects/CouldShary/backend/package.json)
- **Product Perspective**: Defines runtime stack, build pipeline, and Prisma generation hooks for Render/Docker deployment.
- **Low-Level Implementation**: ESM package (`"type": "module"`). Scripts: `dev` (`tsx watch src/server.ts`), `build` (`tsc`), `start` (`node dist/server.js`), `postinstall` (`prisma generate`). Dependencies include Express 5, Prisma 6.19, BullMQ 6.0, ioredis 6.0, Supabase JS, Resend, Sharp, Multer, Bcrypt, Helmet, CORS, Nanoid, `express-rate-limit`.
- **Problems & Solutions**: `@bull-board/*` is absent because BullMQ v6 breaks compatibility with older Bull Board adapters (noted in `server.ts` comments). Either install compatible `@bull-board/*` v6+ or downgrade `bullmq` to v5 if Bull Board UI is needed.

#### [`backend/tsconfig.json`](file:///d:/5. MainProjects/CouldShary/backend/tsconfig.json)
- **Product Perspective**: Guarantees compile-time type safety across API handlers and Prisma models.
- **Low-Level Implementation**: `"module": "NodeNext"`, `"moduleResolution": "NodeNext"`, `"target": "ESNext"`, `"rootDir": "./src"`, `"outDir": "./dist"`, `"strict": true`, `"verbatimModuleSyntax": true`.
- **Solved**: Enforces `.js` relative import extensions required by native Node ESM resolution.

#### [`backend/DockerFile`](file:///d:/5. MainProjects/CouldShary/backend/DockerFile)
- **Product Perspective**: Containerizes the Express API for portable deployment.
- **Low-Level Implementation**: `FROM node:20-alpine`, sets `WORKDIR /src`, copies `package*.json`, runs `RUN npm run dev` (!), copies source, runs `npx prisma generate`, exposes `4000`, `CMD ["node", "dist/server.js"]`.
- **Problems & Solutions**: **Broken build**: `RUN npm run dev` executes `tsx watch` during `docker build` instead of installing packages and compiling TypeScript (`dist/server.js` is never created), and `EXPOSE 4000` mismatches default port `7000`. Fix: replace line 4 with `RUN npm ci`, add `RUN npm run build` after `COPY . .`, and `EXPOSE 7000`.

#### [`backend/.env.example`](file:///d:/5. MainProjects/CouldShary/backend/.env.example) & `backend/.env`
- **Product Perspective**: Documents required environment configuration for developers and CI/CD.
- **Low-Level Implementation**: `backend/.env` holds live local secrets (never commit). `backend/.env.example` lists `POSTGRES_*`, `REDIS_URL`, `MINIO_*`, `S3_*`, `DATABASE_URL`.
- **Problems & Solutions**: `backend/.env.example` is stale from Phase 1 (MinIO/S3) and omits `PORT`, `NODE_ENV`, `FRONTEND_URL`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, `JWT_ACCESS_EXPIRES_IN`, `JWT_REFRESH_EXPIRES_IN`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_STORAGE_BUCKET`, `RESEND_API_KEY`, `EMAIL_FROM`. Update `.env.example` to match Section 6.

#### [`backend/.gitignore`](file:///d:/5. MainProjects/CouldShary/backend/.gitignore)
- **Product Perspective**: Prevents committing credentials, dependencies, and build outputs.
- **Low-Level Implementation**: Ignores `.env*`, `/node_modules`, `/src/generated/prisma`, `/dist`, `/.next`, `/build`, `.DS_Store`, `*.log`.
- **Problems & Solutions**: Does **not** ignore `tmp-uploads/`, so leftover chunked temp files in `backend/tmp-uploads/` can be tracked by git! Add `/tmp-uploads` to `backend/.gitignore`.

#### [`backend/prisma.config.ts`](file:///d:/5. MainProjects/CouldShary/backend/prisma.config.ts)
- **Product Perspective**: Configures Prisma CLI (v6.19+) schema, migrations path, and `DATABASE_URL`.
- **Low-Level Implementation**: Uses `dotenv/config` and `defineConfig` from `prisma/config`.

#### [`backend/prisma/schema.prisma`](file:///d:/5. MainProjects/CouldShary/backend/prisma/schema.prisma)
- **Product Perspective**: Single source of truth for CloudShary's relational domain model (users, nested folders, files, share links, access grants, audit logs).
- **Low-Level Implementation**: Defines PostgreSQL datasource, 3 enums (`Role`, `Visibility`, `Permission`), 6 models, and composite/unique indexes (`[ownerId, contentHash]`, `[fileId, userId]`).
- **Problems & Solutions**:
  1. `File.size` is `Int` (32-bit signed max ~2.14 GB). For >2 GB chunked uploads, migrate to `BigInt`.
  2. `AuditLog` is defined but never populated. Wire audit inserts on login, file delete, share creation/revocation, and admin actions.
  3. All foreign keys default to `ON DELETE RESTRICT`, causing `prisma.user.delete` in `deleteAccountController` to fail. Either use soft-delete exclusively or define explicit `onDelete: Cascade` where appropriate.

#### [`backend/prisma/migrations/.../migration.sql`](file:///d:/5. MainProjects/CouldShary/backend/prisma/migrations/20260805210825_cloud_shary/migration.sql) & [`20260807195830_add_user_suspension/migration.sql`](file:///d:/5. MainProjects/CouldShary/backend/prisma/migrations/20260807195830_add_user_suspension/migration.sql)
- **Product Perspective**: Version-controlled SQL evolution enabling zero-downtime `prisma migrate deploy` in production.
- **Low-Level Implementation**: Migration 1 creates all enums, tables, indexes, and FKs; Migration 2 runs `ALTER TABLE "User" ADD COLUMN "suspended" BOOLEAN NOT NULL DEFAULT false;`.

#### [`backend/src/server.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/server.ts)
- **Product Perspective**: API gateway entrypoint wiring security middleware, route modules, background workers, and repeatable job schedulers.
- **Low-Level Implementation**:
  - Loads `.env` via `dotenv.config()`.
  - Side-effect imports `emailWorker.js`, `cleanupWorkers.js`, `thumbnailWorker.js`, and calls `scheduleReapeatableJobs()` after `app.listen`.
  - Applies `express.json()`, `helmet()`, `cors({ origin: process.env.FRONTEND_URL, credentials: true })`, `cookieParser()`, `express.urlencoded({ extended: true })`.
  - Mounts `/auth`, `/files` (both `filesRoutes` and `chunkedUploadRoutes`), `/folders`, `/` (`shareLinkRoutes` and `fileAccessRoutes`), `GET /me`, and `GET /health`.
  - Listens on `0.0.0.0:${process.env.PORT ?? 7000}`.
- **Problems & Solutions**:
  1. `adminRoutes` is **never mounted** (even though `requireRole` is imported on line 14!). Mount `app.use("/admin", adminRoutes)`.
  2. Missing `app.set("trust proxy", 1)` — behind Render/Vercel reverse proxies, `express-rate-limit` will see the proxy IP for all users or warn on `X-Forwarded-For`.
  3. Bull Board (`/admin/queues`) is commented out without auth guard; when re-enabled, protect with `requireAuth, requireRole("ADMIN")`.
  4. Typo in `scheduleReapeatableJobs`.

#### [`backend/src/db.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/db.ts)
- **Product Perspective**: Shared database connection pool preventing connection exhaustion across controllers and workers.
- **Low-Level Implementation**: Exports singleton `export const prisma = new PrismaClient();`.

#### [`backend/src/redis.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/redis.ts)
- **Product Perspective**: Connects to Redis for BullMQ job queues and chunked upload session tracking.
- **Low-Level Implementation**: Instantiates `new Redis(process.env.REDIS_URL!, { maxRetriesPerRequest: null, retryStrategy(...) })` and attaches a silent `"error"` listener so `ioredis` does not crash the Node process.
- **Problems & Solutions**: Line 10 has `return Math.min(times * 200 * 1000);` — `Math.min` with 1 argument is a no-op returning `times * 200_000` ms (200+ seconds!). Fix to `Math.min(times * 200, 3000)` and log errors inside `redis.on("error", (err) => console.error("[redis]", err.message))`.

#### [`backend/src/supabase.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/supabase.ts)
- **Product Perspective**: Connects backend to Supabase Storage using admin service-role privileges so users never get direct bucket credentials.
- **Low-Level Implementation**: Exports `supabaseAdmin = createClient(SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY, { auth: { persistSession: false } })`.

#### [`backend/src/email.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/email.ts)
- **Product Perspective**: Initializes the Resend SDK for transactional emails.
- **Low-Level Implementation**: Loads `dotenv` and exports `resend = new Resend(process.env.RESEND_API_KEY!)`.

---

### 7.3 Backend Routes (`backend/src/routes/`)

#### [`backend/src/routes/auth.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/routes/auth.ts)
- **Product Perspective**: Exposes authentication lifecycle endpoints protected against credential stuffing and brute-force attacks.
- **Low-Level Implementation**: Configures `authLimiter` (10 req / 15 min per IP) on `/register`, `/login`, `/forgot-password`, `/reset-password`, `/resend-verification`. Leaves `/verify-email`, `/refresh`, and `DELETE /account` (`requireAuth`) outside `authLimiter`.
- **Problems & Solutions**: `DELETE /account` and `POST /verify-email` have no rate limit; add a moderate limiter on `/verify-email` and `/refresh` as well.

#### [`backend/src/routes/files.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/routes/files.ts)
- **Product Perspective**: Exposes standard single-request file upload, download, thumbnail retrieval, and deletion.
- **Low-Level Implementation**: Uses `multer({ storage: multer.memoryStorage(), limits: { fileSize: 50 * 1024 * 1024 } })` and `uploadLimiter` on `POST /upload` and `DELETE /:id`.
- **Problems & Solutions**:
  1. Line 20: `windowMs: 60 * 100` evaluates to **6,000 ms (6 seconds)** instead of 60 seconds, and `max: 20` contradicts the comment `10 upploads per minute per IP`. Fix to `windowMs: 60 * 1000`.
  2. Multer errors (`LIMIT_FILE_SIZE`) are not formatted cleanly via an Express error handler (Express returns HTML 500 by default). Add a JSON error middleware for `MulterError`.

#### [`backend/src/routes/chunkedUpload.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/routes/chunkedUpload.ts)
- **Product Perspective**: Exposes the 4-step resumable chunked upload protocol so large files survive flaky networks and serverless/proxy request timeouts.
- **Low-Level Implementation**: Uses `multer({ storage: multer.memoryStorage() })` and `requireAuth` on:
  - `POST /upload/init`
  - `POST /upload/chunk/:uploadId` (`upload.single("chunk")`)
  - `GET /upload/status/:uploadId`
  - `POST /upload/complete/:uploadId`
- **Problems & Solutions**: `multer` has no `limits.fileSize` cap on individual chunks, allowing a malicious client to send a multi-GB "chunk" and exhaust server RAM. Add `limits: { fileSize: 15 * 1024 * 1024 }`.

#### [`backend/src/routes/folders.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/routes/folders.ts)
- **Product Perspective**: Provides directory CRUD, breadcrumb traversal, and drag-and-drop move operations.
- **Low-Level Implementation**: All routes protected by `requireAuth`: `POST /`, `GET /`, `GET /:id/breadcrumbs`, `PATCH /:id`, `PATCH /:id/move`, `PATCH /files/:id/move`, `DELETE /:id`.
- **Problems & Solutions**: `PATCH /files/:id/move` sits under `/folders` (`/folders/files/:id/move`) rather than `/files/:id/move`, which works with `DashboardContent.tsx` and `FileRowActions.tsx` but is slightly unintuitive REST nesting.

#### [`backend/src/routes/shareLinks.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/routes/shareLinks.ts)
- **Product Perspective**: Manages share-link creation, listing, revocation, and public recipient metadata/download endpoints.
- **Low-Level Implementation**: Configures `passwordAttemptLimiter` (10 req / 15 min keyed by `req.user?.userId ?? ipKeyGenerator(req.ip!)`). Mounts authenticated routes (`POST /files/:fileId/share`, `GET /files/:fileId/share`, `DELETE /share/:id`, `GET /share-links`) and public routes (`GET /share/:token`, `POST /share/:token/download`).
- **Problems & Solutions**: `passwordAttemptLimiter` is applied to `GET /share/:token` as well as `POST /share/:token/download`, meaning merely refreshing a public share page 10 times triggers `429 Too Many Requests`. Remove `passwordAttemptLimiter` from the `GET` metadata route.

#### [`backend/src/routes/fileAccess.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/routes/fileAccess.ts)
- **Product Perspective**: Enables private user-to-user collaboration grants.
- **Low-Level Implementation**: Mounts `POST /files/:fileId/access` and `DELETE /files/:fileId/access/:userId` behind `requireAuth`.
- **Problems & Solutions**: Missing `GET /files/:fileId/access` (causing 404 in `ShareModal.tsx`'s "Specific People" tab) and missing `GET /files/shared-with-me` so recipients can actually discover files shared with them!

#### [`backend/src/routes/admin.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/routes/admin.ts)
- **Product Perspective**: Admin governance API for user moderation, role management, and storage analytics.
- **Low-Level Implementation**: Uses `router.use(requireAuth, requireRole("ADMIN"))`, then defines **inline** Prisma handlers for `GET /users`, `GET /stats`, `PATCH /users/:id/role`, `PATCH /users/:id/suspend`, and `DELETE /users/:id`.
- **Problems & Solutions**:
  1. Never mounted in `server.ts`.
  2. Duplicates `backend/src/controller/adminController.ts` verbatim! Refactor `routes/admin.ts` to call the exported controllers in `adminController.ts` and mount it at `/admin` in `server.ts`.
  3. Inline handlers lack `try/catch` error handling (whereas `adminController.ts` has `try/catch`).

---

### 7.4 Backend Controllers (`backend/src/controller/`)

#### [`backend/src/controller/authController.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/controller/authController.ts)
- **Product Perspective**: Implements full user account lifecycle: registration + verification email, login with suspension/verification gates, password recovery, refresh token rotation, and account deletion.
- **Low-Level Implementation**:
  - `registerController`: validates email & ≥8-char password, checks `deletedAt: null` uniqueness, hashes with bcrypt (12 rounds), creates unverified user, generates 32-byte random token → SHA-256 `emailVerificationTokenHash` (24h expiry), enqueues `verificationEmail`, signs access/refresh tokens & sets `refreshToken` cookie, returns `201 { message }`.
  - `loginController`: verifies password, checks `!user.deletedAt`, blocks `user.suspended` (`403`) and `!user.verified` (`403 { unverified: true }`), sets `httpOnly` `refreshToken` cookie (7d), returns `{ accessToken, user }`.
  - `forgotPasswordController`: generates 32-byte random reset token → SHA-256 `resetPasswordTokenHash` (1h expiry), enqueues reset email.
  - `resetPaaawordController` (typo in export name): hashes submitted token, validates non-expired match, updates `passwordHash` and clears reset fields.
  - `deleteAccountController`: checks password, recursively deletes root folders, soft-deletes root files, revokes share links, calls `prisma.user.delete`, clears `refreshToken` cookie.
  - `verifyEmailController`: hashes submitted token, validates expiry, sets `verified: true` and clears token fields.
  - `resendVerificationController`: regenerates 24h verification token for unverified users and enqueues email.
  - `refreshTokenController`: verifies `req.cookies.refreshToken`, loads user, rotates both access & refresh tokens.
- **Solved**: SHA-256 token hashing for DB lookup, 7-day `httpOnly` refresh token rotation, suspension + verification enforcement on login.
- **Problems & Solutions**:
  1. **Critical security bug (`deleteAccountController` line 290)**: `!(verifyPassword(password, user.passwordHash))` lacks `await` and `return` — any password deletes the account!
  2. **Critical FK crash (`deleteAccountController` line 335)**: `prisma.user.delete` fails if the user has any `File`, `Folder`, `ShareLink`, or `FileAccessGrant` (`ON DELETE RESTRICT`). Use soft-delete (`deletedAt: now`, scrub PII) instead of `prisma.user.delete`.
  3. **Missing `return` (`loginController` line 112)**: Missing `return` after `res.status(400)` causes double-send crash.
  4. **Email enumeration leak (`forgotPasswordController` line 192)**: Returns `404` when user doesn't exist vs `200` when user exists. Always return `200`.
  5. **Broken response shape (`resendVerificationController` line 402)**: Returns `{ generic }` instead of `generic`, so `login/page.tsx`'s `data.message` is `undefined`.
  6. **Suspended user refresh (`refreshTokenController` line 419)**: Checks `user.deletedAt` but not `user.suspended`. Block if `user.suspended`.
  7. **Cross-site cookie (`sameSite: "lax"`)**: Fails when Vercel frontend calls Render backend. Use `sameSite: process.env.NODE_ENV === "production" ? "none" : "lax"`.
  8. **Unnecessary tokens on register (`registerController` lines 69–84)**: Sets auth cookies for an unverified user even though they cannot log in yet; remove token signing on register.
  9. **Unused import**: `import { error } from "console"` on line 9; typo `errpr` on line 353; `registerController` queries `findUnique({ where: { email, deletedAt: null } })` — if a soft-deleted user re-registers with the same email, `email` unique constraint throws `P2002` (`500`).

#### [`backend/src/controller/uploadFileController.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/controller/uploadFileController.ts)
- **Product Perspective**: Handles standard ≤50 MB drag-and-drop uploads, deduplication, signed downloads, image thumbnails, and soft-deletion.
- **Low-Level Implementation**:
  - `uploadFileController`: validates `req.file` and `ALLOWED_MIME_TYPES` allowlist, computes SHA-256 `contentHash`, deduplicates against active files owned by user, otherwise uploads `buffer` to Supabase at `${userId}/${randomUUID()}${ext}`, creates `prisma.file`, enqueues `generate-thumbnail` job in `thumbnailQueue`.
  - `downloadFileController`: verifies file exists and `!deletedAt`, checks ownership OR `prisma.fileAccessGrant`, issues 5-minute signed URL.
  - `thumbnailController`: verifies ownership and `file.thumbnailKey`, returns 5-minute signed URL.
  - `deleteFileController`: verifies ownership, sets `file.deletedAt = new Date()`, revokes all active `ShareLink`s for the file.
- **Solved**: Per-user SHA-256 deduplication before Supabase upload; automatic link revocation on file deletion; short-lived signed URLs.
- **Problems & Solutions**:
  1. **Missing `return` on line 82**: If Supabase upload fails, still creates a DB `File` row and crashes sending `201`. Add `return`.
  2. **Deduplicated images miss thumbnails**: When `existing` is matched (lines 47–64), `thumbnailKey: existing.thumbnailKey` is not copied and `thumbnailQueue` is not triggered. Copy `existing.thumbnailKey` (or enqueue if null).
  3. **MIME spoofing**: Trusts client `Content-Type` (`req.file.mimetype`) without checking magic bytes (`file-type` package).
  4. **Inconsistent access in `thumbnailController`**: Checks only `ownerId`, ignoring `FileAccessGrant` (unlike `downloadFileController`). Also doesn't validate `folderId` ownership on upload!
  5. **Unused import**: `import { error } from "console"`.

#### [`backend/src/controller/uploadChunkedController.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/controller/uploadChunkedController.ts)
- **Product Perspective**: Powers resilient large-file uploads from browser to server temp disk and finally to Supabase Storage, with Redis state for pause/resume across refreshes.
- **Low-Level Implementation**:
  - Creates `backend/tmp-uploads` at module load (`fs.mkdirSync`).
  - `initializeController`: validates fields & `ALLOWED_MIME_TYPES`, creates empty temp file `tmp-uploads/${uploadId}`, stores metadata hash in Redis (`upload:${uploadId}`, 24h TTL).
  - `chunkUploadController`: verifies Redis session & `ownerId`, appends `req.file.buffer` to `tempFilePath`, increments `receivedChunks`.
  - `statusController`: returns `{ receivedChunks, totalChunks }` from Redis.
  - `completeUploadController`: verifies `receivedChunks === totalChunks`, reads `tempFilePath` via `readFile`, hashes SHA-256, checks per-user dedup, streams `fs.createReadStream` (`duplex: "half"`) to Supabase if new, unlinks temp file, deletes Redis key, creates `prisma.file`.
- **Solved**: Survives page refreshes/network drops; streams assembled file to Supabase; deduplicates before uploading.
- **Problems & Solutions**:
  1. **OOM on large files**: `await readFile(session.tempFilePath)` buffers the entire file into RAM just to compute SHA-256! Stream-hash with `createReadStream` instead.
  2. **Chunk corruption on retry**: `chunkIndex` is destructured on line 73 and **never used**! If a client retries chunk `i` after a dropped response, `appendFile` writes chunk `i` twice. Validate `Number(chunkIndex) === Number(session.receivedChunks)` (or store per-chunk files `uploadId.part.i` and concatenate on complete).
  3. **Missing `thumbnailQueue.add`**: Chunked image uploads never get thumbnails! Enqueue `thumbnailQueue` in `completeUploadController`.
  4. **Authorization gap in `statusController`**: Does not verify `session.ownerId === req.user!.userId`.
  5. **Orphaned temp files**: `tmp-uploads/` currently contains 7 stale files because Redis TTL expiration doesn't delete local temp files. Add a cleanup sweep in `cleanupWorkers.ts` for files older than 24h without active Redis keys.
  6. **0-byte files**: `if (!size || !totalChunks)` rejects empty files (`0` is falsy). Also doesn't validate `folderId` ownership.

#### [`backend/src/controller/folderController.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/controller/folderController.ts)
- **Product Perspective**: Enables nested folder hierarchy, breadcrumb path resolution, drag-and-drop organization, and recursive deletion.
- **Low-Level Implementation**:
  - `createFolderController`: verifies optional `parentFolderId` exists, isn't deleted, and belongs to user.
  - `listContentController`: `Promise.all` fetching non-deleted `folders` and `files` sorted by `name: "asc"`.
  - `breadcrumbController`: walks `parentFolderId` upward via loop, verifying `ownerId`, unshifting `{ id, name }`.
  - `renameController`: checks existence/ownership, updates `name`.
  - `moveFolderController`: checks self-move and walks ancestor chain of `newParentFolderId` to prevent circular folder graphs.
  - `moveFileController`: validates file ownership and target folder ownership, updates `file.folderId`.
  - `deleteFolderController` / `softDeleteFolderRecursive`: recursively deletes child folders, sets `deletedAt = now` on files inside each folder, and calls `prisma.folder.delete`.
- **Solved**: Prevents cyclic folder nesting (`A -> B -> A`); enforces ownership on both source and destination during moves.
- **Problems & Solutions**:
  1. **Hard-delete bug in `softDeleteFolderRecursive` (line 363)**: Calls `prisma.folder.delete` instead of `prisma.folder.update({ data: { deletedAt: now } })` (leaving soft-deleted `File` records detached via `ON DELETE SET NULL` and making folder recovery impossible).
  2. **Missing validation**: `renameController` doesn't reject empty/missing `name`; `listContentController` doesn't check if `folderId` exists or belongs to another user (returns empty arrays instead of 403/404); `moveFileController` variable is confusingly named `folderId` (line 243) when it holds `fileId`.
  3. **Status codes**: `renameController`, `moveFolderController`, and `moveFileController` return `201` on `PATCH` instead of `200`.

#### [`backend/src/controller/sharLinksController.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/controller/sharLinksController.ts)
- **Product Perspective**: Powers link creation (password, expiry, max downloads, optional recipient email), link management dashboard, revocation, and recipient download flow.
- **Low-Level Implementation**:
  - `createLinkController`: verifies file exists & belongs to user, hashes optional password with `bcrypt`, creates `ShareLink` (`nanoid(12)`), optionally enqueues `shareNotificationEmail`, strips `passwordHash` from response.
  - `listFileLinkController`: lists non-revoked links for a specific file (owner-only).
  - `revokeController`: verifies `link.createdById === req.user!.userId`, sets `revokedAt`.
  - `shareLinkMetadate` (typo): checks revoked, expired (`410`), download limit (`410`), deleted file (`404`), returns `{ file: { name, size, mimeType }, requiresPassword, visibility }`.
  - `passwordDownloadLinkController`: re-validates all link constraints, verifies bcrypt password if present (`401`), generates 5-minute Supabase signed URL, increments `downloadCount`.
  - `shareLinksController`: paginated list of user's links with computed status (`active`, `revoked`, `expired`, `limit_reahced`).
- **Solved**: Never leaks `passwordHash`; enforces expiry & download caps at access time; strips sensitive fields on public metadata.
- **Problems & Solutions**:
  1. **Broken pagination (`line 272`)**: `Number(req.params.page)` instead of `Number(req.query.page)` — `GET /share-links?page=2` always returns page 1!
  2. **Typo & casing mismatch (`lines 291, 294, 300`)**: Returns `"limit_reahced"` (frontend expects `"limit_reached"`) and `"Visibility"` (frontend expects `"visibility"`).
  3. **`PRIVATE` visibility is unenforced**: `ShareLink.visibility` (`PUBLIC` vs `PRIVATE`) is stored and returned, but `shareLinkMetadate` and `passwordDownloadLinkController` never check authentication/grants when `visibility === "PRIVATE"`.
  4. **Race condition on `maxDownloads`**: `downloadCount` check (line 216) and `increment: 1` (line 253) are separate queries. Under concurrent requests, `downloadCount` can exceed `maxDownloads`. Use an atomic conditional update or `$transaction`.
  5. **File-deletion bypass (`shareLinksController`)**: Should also handle/label links whose `file.deletedAt` is set (`revoked` is set on delete, so usually fine unless restored). Also returns `201` on `GET /share-links` instead of `200`.

#### [`backend/src/controller/fileAccessController.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/controller/fileAccessController.ts)
- **Product Perspective**: Grants or revokes private per-user permissions (`VIEW`, `DOWNLOAD`, `EDIT`) by email.
- **Low-Level Implementation**:
  - `accessController`: validates file ownership, looks up `targetUser` by email (`404` if missing), upserts `FileAccessGrant` on composite key `fileId_userId`, returns `201 { grant }`.
  - `deleteAccessController`: validates file ownership, deletes `FileAccessGrant`.
- **Problems & Solutions**:
  1. Missing `listAccessController` (`GET /files/:fileId/access`), which `ShareModal.tsx` requires.
  2. Missing `file.deletedAt` check, missing `permission` enum validation, `deleteAccessController` throws `500` (`P2025`) if grant doesn't exist, and `Permission` levels (`VIEW` vs `DOWNLOAD` vs `EDIT`) are never differentiated in `downloadFileController` (any grant allows download).

#### [`backend/src/controller/adminController.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/controller/adminController.ts)
- **Product Perspective**: Provides admin API logic for user listing with storage usage, global platform stats, role switching, suspension, and user deletion.
- **Low-Level Implementation**: Exports `allUsersController`, `statsController`, `userroleController`, `userssuspendController`, `deleteuserController` with `try/catch` error handling and self-modification guards (prevents admin from demoting, suspending, or deleting themselves).
- **Problems & Solutions**: Currently **dead code** because `routes/admin.ts` rewrote all 5 handlers inline and `server.ts` didn't mount `routes/admin.ts`. Wire `routes/admin.ts` to this controller and mount it in `server.ts`.

---

### 7.5 Backend Queues, Workers, Middleware, Templates & Utils

#### [`backend/src/middleware/auth.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/middleware/auth.ts)
- **Product Perspective**: Central authentication and RBAC enforcement layer for all protected endpoints.
- **Low-Level Implementation**: Augments `Express.Request` with `user?: JwtPayLoad`. `requireAuth` parses `Authorization: Bearer <token>` and verifies via `verifyAccessToken`; `requireRole(role)` checks `req.user?.role !== role` (`403`).
- **Problems & Solutions**: `requireAuth` is stateless — if an admin suspends or deletes a user, their existing access token remains valid until expiry (e.g., 15m). Acceptable for short-lived JWTs if `refreshTokenController` blocks suspended users (currently missing!).

#### [`backend/src/queues/index.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/queues/index.ts)
- **Product Perspective**: Decouples slow I/O (emails, image resizing, DB sweeps) from user HTTP response latency.
- **Low-Level Implementation**: Exports three BullMQ `Queue` instances backed by `redis`: `emailQueue`, `cleanupQueue`, `thumbnailQueue`.

#### [`backend/src/queues/scheduler.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/queues/scheduler.ts)
- **Product Perspective**: Automates platform hygiene (link expiry, user warnings, purge schedules) without manual cron scripts.
- **Low-Level Implementation**: `scheduleReapeatableJobs()` registers 3 BullMQ `upsertJobScheduler` jobs on `cleanupQueue`: `deactivate-expired-links` (15m), `purge-soft-deleted-files` (24h), `send-expiry-reminders` (1h).
- **Problems & Solutions**: Function name typo (`Reapeatable`). In multi-instance deployments, `upsertJobScheduler` is idempotent by scheduler ID, which is good.

#### [`backend/src/workers/emailWorker.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/workers/emailWorker.ts)
- **Product Perspective**: Reliably delivers verification, password reset, share, and expiry emails with automatic retry on provider failure.
- **Low-Level Implementation**: BullMQ `Worker` on `"email"` calling `resend.emails.send({ from: EMAIL_FROM, to, subject, html })` and throwing on `error` so BullMQ retries.

#### [`backend/src/workers/thumbnailWorker.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/workers/thumbnailWorker.ts)
- **Product Perspective**: Generates lightweight preview thumbnails asynchronously after image uploads so dashboards stay fast.
- **Low-Level Implementation**: BullMQ `Worker` on `"thumbnail"`. Ignores non-`image/*` files, downloads original from Supabase, resizes with `sharp(buffer).resize(300, 300, { fit: "inside", withoutEnlargement: true }).jpeg({ quality: 80 })`, uploads to `thumbnails/...jpg`, updates `prisma.file.thumbnailKey`.
- **Problems & Solutions**: `svg` (`image/svg+xml`) or malformed images could fail or blow up memory; constrain `ALLOWED_MIME_TYPES` (already excludes SVG) and note `thumbnailQueue` isn't called in `uploadChunkedController.ts`. Also no concurrency or retry limit tuned on worker options.

#### [`backend/src/workers/cleanupWorkers.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/workers/cleanupWorkers.ts)
- **Product Perspective**: Enforces link expiration, notifies creators before links expire, and permanently reclaims storage from old deleted files.
- **Low-Level Implementation**: BullMQ `Worker` on `"cleanup"` handling:
  - `deactivate-expired-links`: `updateMany` setting `revokedAt` where `expiresAt < now && revokedAt == null`.
  - `purge-soft-deleted-files`: queries files with `deletedAt < 30 days ago` and logs `"Would permanently purge file..."`.
  - `send-expiry-reminders`: queries links expiring in `<24h` and adds `expiryReminderEmail` to `emailQueue`.
- **Problems & Solutions**:
  1. `purge-soft-deleted-files` is a **dry-run stub**! Before deleting from Supabase, check if any other active `File` shares `file.storageKey` (due to deduplication!), then remove `storageKey` & `thumbnailKey` from Supabase and hard-delete DB records (after removing dependent `ShareLink`/`FileAccessGrant` rows).
  2. `send-expiry-reminders` runs **hourly** for links expiring within 24h without tracking whether a reminder was already sent — resulting in up to **24 duplicate emails per link**! Add `reminderSentAt DateTime?` on `ShareLink` or cache `reminded:${link.id}` in Redis.
  3. Also add cleanup for abandoned files in `backend/tmp-uploads/`.

#### [`backend/src/templates/emailTemplates.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/templates/emailTemplates.ts)
- **Product Perspective**: Branded HTML email templates for onboarding, sharing notifications, and expiry warnings.
- **Low-Level Implementation**: Exports `verificationEmail`, `shareNotificationEmail`, `expiryReminderEmail`.
- **Problems & Solutions**:
  1. Interpolates `name` and `fileName` directly into HTML without escaping (`<`, `>`, `&`, `"`), creating HTML/phishing injection risk in emails. Escape user-controlled strings!
  2. `hoursLeft: Number` uses boxed `Number` instead of primitive `number`, and subject has a missing closing quote (`"${fileName} expires soon.`).
  3. `forgotPasswordController` inlines its own HTML instead of using a template here; move `resetPasswordEmail` into this file.

#### [`backend/src/utils/jwt.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/utils/jwt.ts)
- **Product Perspective**: Encapsulates stateless session token signing and verification.
- **Low-Level Implementation**: Defines `JwtPayLoad` (`userId`, `role`) and exports `signAccessToken`, `signRefreshToken`, `verifyAccessToken`, `verifyRefreshToken` using separate `JWT_ACCESS_SECRET` and `JWT_REFRESH_SECRET`.
- **Solved**: Separate secrets prevent refresh tokens from being accepted as access tokens and vice versa.

#### [`backend/src/utils/password.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/utils/password.ts)
- **Product Perspective**: Secures user and share-link passwords at rest against rainbow-table and brute-force attacks.
- **Low-Level Implementation**: Uses `bcrypt` with `SALT_ROUNDS = 12` (`hashPassword`, `verifyPassword`).

#### [`backend/src/utils/total.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/utils/total.ts)
- **Product Perspective**: Intended centralized share-token generator utility.
- **Low-Level Implementation**: Exports `generateShareToken()` returning `nanoid(12)`.
- **Problems & Solutions**: Unused dead file (`sharLinksController.ts` imports `nanoid` directly); file is also misnamed (`total.ts` vs comment `token.ts`). Either import and use it or remove it.

#### [`backend/src/scripts/test-upload.ts`](file:///d:/5. MainProjects/CouldShary/backend/src/scripts/test-upload.ts)
- **Product Perspective**: Standalone smoke test to verify Supabase Storage credentials and bucket permissions before debugging API routes.
- **Low-Level Implementation**: Uses `supabaseAdmin` to upsert `"test.txt"` containing `"hello world"`.

#### `backend/tmp-uploads/*` (7 files)
- **Product Perspective**: Temporary disk staging area for chunked uploads prior to Supabase streaming.
- **Low-Level Implementation**: 7 zero-byte leftover files (`CvfMAmbMs83LlEMaP62ay`, `MK3JVLEo3TbYkTJOXI4YL`, `OR6zqP52ftFxU2clvVUFI`, `RqrKjAKz8jHa9BRlk9ki1`, `vPD69KaXNxOz3vheYbRNT`, `WVBzWfU0uAHBQkQ0zfPC2`, `XZqZ2sXoz-BgdzSBY0PMS`) from interrupted/abandoned `POST /files/upload/init` calls.
- **Problems & Solutions**: Delete these stale files, add `tmp-uploads` to `.gitignore`, and add a periodic disk cleanup job in `cleanupWorkers.ts`.

---

### 7.6 Frontend Configuration & Core Libraries (`frontend/` & `frontend/lib/`)

#### [`frontend/package.json`](file:///d:/5. MainProjects/CouldShary/frontend/package.json)
- **Product Perspective**: Manages Next.js App Router, Tailwind v4, Base UI + shadcn primitives, icons, and notifications.
- **Low-Level Implementation**: Next `16.2.12`, React `19.2.4`, `@base-ui/react`, `lucide-react`, `sonner`, `next-themes`, `class-variance-authority`, `tailwind-merge`, `@supabase/supabase-js` (note: `@supabase/supabase-js` is in frontend `package.json` even though frontend never talks to Supabase directly—it can be removed).

#### [`frontend/DockerFile`](file:///d:/5. MainProjects/CouldShary/frontend/DockerFile)
- **Product Perspective**: Multi-stage production Docker build for Next.js.
- **Low-Level Implementation**: Stage 1 (`builder`) installs via `npm ci` and runs `npm run build`; Stage 2 copies `.next`, `node_modules`, `package.json`, `public` and starts on port `3000`.
- **Problems & Solutions**: `NEXT_PUBLIC_API_BASE_URL` is baked at build time by Next.js — pass it as an `ARG`/`ENV` before `RUN npm run build` if deploying with Docker.

#### [`frontend/.env.example`](file:///d:/5. MainProjects/CouldShary/frontend/.env.example) & `frontend/.env.local`
- **Product Perspective**: Documents frontend API base URL configuration.
- **Low-Level Implementation**: Defines `NEXT_PUBLIC_API_BASE_URL`.

#### [`frontend/next.config.ts`](file:///d:/5. MainProjects/CouldShary/frontend/next.config.ts), [`tsconfig.json`](file:///d:/5. MainProjects/CouldShary/frontend/tsconfig.json), [`components.json`](file:///d:/5. MainProjects/CouldShary/frontend/components.json), [`eslint.config.mjs`](file:///d:/5. MainProjects/CouldShary/frontend/eslint.config.mjs), [`postcss.config.mjs`](file:///d:/5. MainProjects/CouldShary/frontend/postcss.config.mjs), [`next-env.d.ts`](file:///d:/5. MainProjects/CouldShary/frontend/next-env.d.ts), [`frontend/.gitignore`](file:///d:/5. MainProjects/CouldShary/frontend/.gitignore), [`frontend/README.md`](file:///d:/5. MainProjects/CouldShary/frontend/README.md)
- **Product Perspective**: Standard Next.js 16 + TypeScript + Tailwind v4 + ESLint + shadcn (`base-nova`) scaffolding and `@/*` path alias configuration.
- **Low-Level Implementation**: `components.json` maps `@/components`, `@/lib/utils`, `@/components/ui`, `@/lib`, `@/hooks` with `lucide` icons and CSS variables.

#### [`frontend/lib/config.ts`](file:///d:/5. MainProjects/CouldShary/frontend/lib/config.ts)
- **Product Perspective**: Centralizes backend API origin switching between local dev and production.
- **Low-Level Implementation**: Exports `API_BASE = process.env.NEXT_PUBLIC_API_BASE_URL || "https://couldshary.onrender.com"`.
- **Problems & Solutions**: Silently falls back to the author's Render URL if `.env.local` is missing, which can surprise local devs who forget `.env.local`. Prefer failing loudly or falling back to `http://localhost:7000` in development.

#### [`frontend/lib/api.ts`](file:///d:/5. MainProjects/CouldShary/frontend/lib/api.ts)
- **Product Perspective**: Ensures seamless user sessions by automatically refreshing expired JWT access tokens in the background without kicking users out mid-workflow.
- **Low-Level Implementation**: `apiFetch(path, options, _retried)` attaches `Authorization: Bearer <accessToken>` from `localStorage`, sets `credentials: "include"` for the `httpOnly` refresh cookie, automatically sets `Content-Type: application/json` for non-`FormData` bodies, and on `401` awaits a deduplicated singleton `refreshAccessToken()` (`POST /auth/refresh`) before retrying once or clearing storage and redirecting to `/login`.
- **Solved**: Prevents concurrent-401 refresh storms via shared `refreshPromise`.
- **Problems & Solutions**: Storing `accessToken` in `localStorage` exposes it to XSS; `refreshToken` is safely `httpOnly`, and `accessToken` can be kept in React memory (`authContext`) instead for stronger XSS resilience. Also doesn't support `204 No Content` responses (`res.json()` would fail if added later).

#### [`frontend/lib/authContext.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/lib/authContext.tsx)
- **Product Perspective**: Provides reactive authentication state (`user`, `accessToken`, `isLoading`, `login`, `logout`) to all client pages and header navigation.
- **Low-Level Implementation**: React Context backed by `localStorage`.
- **Problems & Solutions**:
  1. **Duplicate `useEffect` (lines 27–37 and 39–52)**: Two `useEffect` hooks read the exact same `localStorage` keys on mount, and the first one calls `JSON.parse(storedUser)` **without `try/catch`** (defeating the `try/catch` in the second hook!). Remove the first `useEffect`.
  2. `logout()` only clears client `localStorage` — it doesn't call a backend `/auth/logout` endpoint to clear the `httpOnly` `refreshToken` cookie (meaning refresh cookie stays valid for 7 days!). Add a backend `POST /auth/logout` that clears the cookie and call it from `logout()`.

#### [`frontend/lib/chunkedUpload.ts`](file:///d:/5. MainProjects/CouldShary/frontend/lib/chunkedUpload.ts)
- **Product Perspective**: Powers large-file uploads with progress bars, retry resilience, and automatic resume after page reload.
- **Low-Level Implementation**: Slices `File` into `10 MB` chunks (`CHUNK_SIZE`), checks `uploadSessionStore` in IndexedDB by fingerprint, queries `GET /files/upload/status/:uploadId` if found, otherwise calls `POST /files/upload/init`, uploads sequential chunks with up to 3 exponential-backoff retries (`1000 * attempt`), reports `onProgress(%)`, calls `POST /files/upload/complete/:uploadId`, and deletes the IndexedDB session.
- **Problems & Solutions**:
  1. Uses raw `fetch` with `localStorage.getItem("accessToken")` instead of `apiFetch` — if the 15-minute access token expires during a large upload, chunks fail with `401` instead of refreshing!
  2. `0`-byte files yield `totalChunks = 0`, failing backend `!totalChunks` check (`Math.max(1, ...)` needed if empty files are allowed).
  3. Sends chunks without `credentials: "include"`.

#### [`frontend/lib/uploadSessionStore.ts`](file:///d:/5. MainProjects/CouldShary/frontend/lib/uploadSessionStore.ts)
- **Product Perspective**: Persists active upload metadata across browser refreshes without cluttering `localStorage`.
- **Low-Level Implementation**: Native IndexedDB wrapper (`file-upload-sessions` DB, `sessions` store keyed by `fingerprint = "${file.name}-${file.size}-${file.lastModified}"`) exporting `getFileFingerprint`, `saveUploadSession`, `getUploadSession`, `deleteUploadSession`.
- **Problems & Solutions**: Old abandoned sessions stay in IndexedDB forever if the user never re-uploads that exact file; prune entries older than 24h (`createdAt`).

#### [`frontend/lib/useDocumentTitle.ts`](file:///d:/5. MainProjects/CouldShary/frontend/lib/useDocumentTitle.ts)
- **Product Perspective**: Updates browser tab titles per page (`<Title> · CloudShary`) for multi-tab clarity.
- **Low-Level Implementation**: Simple `useEffect` setting `document.title`.

#### [`frontend/lib/utils.ts`](file:///d:/5. MainProjects/CouldShary/frontend/lib/utils.ts)
- **Product Perspective**: Standard Tailwind class merging helper for shadcn components.
- **Low-Level Implementation**: Exports `cn(...inputs: ClassValue[])` wrapping `clsx` + `twMerge`.

---

### 7.7 Frontend App Router Pages (`frontend/app/`)

#### [`frontend/app/layout.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/layout.tsx) & [`frontend/app/globals.css`](file:///d:/5. MainProjects/CouldShary/frontend/app/globals.css)
- **Product Perspective**: Global typography (`Geist` & `Geist_Mono`), global auth state (`AuthProvider`), toast notifications (`Toaster`), and Tailwind v4 design tokens.
- **Low-Level Implementation**: `layout.tsx` wraps `{children}` in `<AuthProvider>` and `<Toaster />`. `globals.css` configures OKLCH light/dark CSS variables and hides root scrollbars (`scrollbar-width: none`, `::-webkit-scrollbar { display: none }`).
- **Problems & Solutions**:
  1. Hiding scrollbars globally (`html, body`) hurts desktop accessibility/discoverability on long lists.
  2. `Toaster` calls `useTheme()` from `next-themes`, yet `RootLayout` does not wrap children in `<ThemeProvider>` (works via `"system"` default, though explicit light/dark pages use hardcoded `bg-black`/`bg-zinc-50` classes).

#### [`frontend/app/page.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/page.tsx)
- **Product Perspective**: Conversion-focused landing page explaining CloudShary's value ("Private, Protected, Simple") with CTAs to `/register` and `/login`, plus auto-redirect to `/dashboard` for logged-in users.
- **Low-Level Implementation**: Client component checking `useAuth()` (`if (user) return null` prevents flash before `router.push("/dashboard")`) and rendering `<GithubStarButton />`.

#### [`frontend/app/loading.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/loading.tsx), [`frontend/app/error.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/error.tsx), [`frontend/app/not-found.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/not-found.tsx)
- **Product Perspective**: Polished dark-mode fallback UIs for Next.js route suspense loading, uncaught runtime crashes (`GlobalError` with `reset()`), and 404 routes.
- **Low-Level Implementation**: Standard Next.js App Router special files. Note `error.tsx` renders `<html><body>` (which is technically the convention for `global-error.tsx` rather than `error.tsx`, though Next tolerates it in most cases — rename to `global-error.tsx` or remove outer `<html><body>` inside `error.tsx`).

#### [`frontend/app/register/page.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/register/page.tsx)
- **Product Perspective**: User onboarding form enforcing name, email, ≥8-char password, and clear "Check your email" post-submit confirmation so users understand email verification is required before login.
- **Low-Level Implementation**: Plain `fetch` to `POST /auth/register`, redirects authenticated users to `/dashboard`, switches to confirmation view on `201`.

#### [`frontend/app/verify-email/[token]/page.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/verify-email/[token]/page.tsx)
- **Product Perspective**: One-click email verification landing page linked from onboarding emails.
- **Low-Level Implementation**: Reads `token` via `useParams()`, automatically `POST`s `{ token }` to `/auth/verify-email` on mount, renders `loading` → `success` / `error` state with link to `/login`.

#### [`frontend/app/login/page.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/login/page.tsx)
- **Product Perspective**: Frictionless sign-in page with a one-click **"Autofill demo credentials"** helper (`systemfirst307@gmail.com` / `Deamon@123`), forgot-password link, and inline "Resend verification email" action when backend returns `unverified: true`.
- **Low-Level Implementation**: Plain `fetch` to `POST /auth/login` with `credentials: "include"`, calls `authContext.login(data.accessToken, data.user)`, redirects to `/dashboard`.
- **Problems & Solutions**: `handleResend` reads `data.message`, which is `undefined` because backend `resendVerificationController` wraps it as `{ generic: { message } }`. Also, keeping live demo credentials hardcoded in client code means anyone can modify/abuse that shared demo account unless a periodic demo-reset worker is added.

#### [`frontend/app/forgot-password/page.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/forgot-password/page.tsx) & [`frontend/app/reset-password/[token]/page.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/reset-password/[token]/page.tsx)
- **Product Perspective**: Self-service password recovery flow with anti-enumeration UX ("If that email is registered...") and password confirmation check.
- **Low-Level Implementation**: `forgot-password` `POST`s `{ email }` to `/auth/forgot-password` and always shows success in `finally`. `reset-password/[token]` validates `password === confirmPassword` and `POST`s `{ token, newPassword }` to `/auth/reset-password`, redirecting to `/login`.
- **Problems & Solutions**: `reset-password/[token]/page.tsx` line 73 has `<div rounded-xl className="...">` — `rounded-xl` is a bare attribute instead of inside `className`.

#### [`frontend/app/dashboard/page.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/dashboard/page.tsx) & [`frontend/app/dashboard/DashboardContent.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/dashboard/DashboardContent.tsx)
- **Product Perspective**: Main file manager workspace: browse folders via `?folder=<id>` URL state, navigate breadcrumbs, create folders, drag-and-drop upload files, drag files onto folders or `Root` breadcrumb to reorganize, preview files, share, move, or delete.
- **Low-Level Implementation**: `page.tsx` wraps `DashboardContent` in `<Suspense fallback={<Loading />}>` (required by Next.js for `useSearchParams()`). `DashboardContent` fetches `GET /folders?folderId=...` and `GET /folders/:id/breadcrumbs`, wires HTML5 `draggable` + `onDrop` to `PATCH /folders/files/:id/move`, renders `<FileDropzone>`, `<CreateFolderDialog>`, `<ShareModal>`, `<FileRowActions>`, and `<FilePreviewDialog>`.
- **Problems & Solutions**:
  1. Clicking a file sets `previewFile` and mounts `<FilePreviewDialog open={true} />`, which **never fetches the preview URL** because `loadPreview()` isn't inside a `useEffect`!
  2. Folders in the list have no Rename / Move / Delete actions in the UI (even though backend `PATCH /folders/:id`, `PATCH /folders/:id/move`, and `DELETE /folders/:id` all exist!).
  3. No search, sorting, pagination, thumbnail previews in file rows, or "Shared with me" view.

#### [`frontend/app/links/page.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/links/page.tsx)
- **Product Perspective**: Dedicated management console where users audit all created share links across files, monitor download counts/expiration, copy URLs, and revoke active links.
- **Low-Level Implementation**: Calls `GET /share-links?page=${p}&limit=10`, renders responsive table/cards with status indicator, expiry/download counts, Copy & Revoke (`DELETE /share/:id`), and pagination controls.
- **Problems & Solutions**:
  1. Backend returns `status: "limit_reahced"` and `Visibility` (capital V), whereas this page expects `"limit_reached"` and `visibility` (showing blank visibility and `undefined` status label when limit is reached!).
  2. Backend ignores `?page=` (reads `req.params.page`), so Next/Previous pagination reloads page 1!
  3. Line 204 missing spaces in Tailwind class string: `` `h-1.5w-1.5rounded-full${...}` ``, and `bg-white` dot on white background is invisible!
  4. Doesn't call `useDocumentTitle("My Links")`.

#### [`frontend/app/share/[token]/page.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/share/[token]/page.tsx)
- **Product Perspective**: Clean, unauthenticated public recipient download experience supporting password entry and clear expired/revoked/limit-reached error states.
- **Low-Level Implementation**: Plain `fetch` (deliberately NOT `apiFetch`, so a `401 Incorrect password` does not trigger JWT refresh/login redirect) to `GET /share/:token` and `POST /share/:token/download`, then sets `window.location.href = data.url` to download from Supabase signed URL.
- **Problems & Solutions**: `window.location.href = data.url` navigates the tab to previewable files (images/PDFs) if Supabase doesn't send `Content-Disposition: attachment` (or doesn't open in a new tab). Consider passing `{ download: true }` in backend `createSignedUrl(key, 300, { download: link.file.name })` or `<a download>`.

#### [`frontend/app/settings/page.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/settings/page.tsx)
- **Product Perspective**: Account info display and Danger Zone self-service account deletion with password confirmation dialog.
- **Low-Level Implementation**: Reads `user` from `useAuth()`, sends `DELETE /auth/account` with `{ password }`, calls `logout()`, redirects to `/`.
- **Problems & Solutions**:
  1. Does not check `isLoading` from `useAuth()` before redirecting (`if (!user) router.replace("/login")`) — refreshing `/settings` immediately kicks logged-in users to `/login`!
  2. Uses raw `fetch` instead of `apiFetch` (no auto-refresh on expired token).
  3. Triggered against currently broken backend `deleteAccountController` (missing `await` + FK constraint error).

#### [`frontend/app/admin/users/page.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/admin/users/page.tsx)
- **Product Perspective**: Platform administration dashboard for inspecting total users/files/storage, promoting/demoting admins, suspending abusive accounts, and deleting users.
- **Low-Level Implementation**: Parallel `apiFetch("/admin/users")` and `apiFetch("/admin/stats")`, inline optimistic state updates on `PATCH /admin/users/:id/role`, `PATCH /admin/users/:id/suspend`, `DELETE /admin/users/:id`.
- **Problems & Solutions**:
  1. **Currently non-functional (404)** because `adminRoutes` is not mounted in `backend/src/server.ts`.
  2. Uses native `confirm()` instead of `<AlertDialog>`, lacks `<AppHeader />`, and relies on light/default tokens while other pages use explicit zinc themes.

#### [`frontend/app/docs/page.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/docs/page.tsx) & [`frontend/app/demo/page.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/demo/page.tsx)
- **Product Perspective**: In-app product documentation (`/docs`) and A-to-Z file lifecycle visual walkthrough (`/demo`) explaining CloudShary's 6-service architecture to evaluators and users.
- **Low-Level Implementation**: Server Components rendering `<AppHeader />` (which returns `null` if logged out, so unauthenticated visitors see no header/back nav on `/docs` or `/demo`).

#### [`frontend/app/terms/page.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/terms/page.tsx) & [`frontend/app/privacy/page.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/app/privacy/page.tsx)
- **Product Perspective**: Legal compliance pages linked from Login and Register forms.
- **Low-Level Implementation**: Static Next.js Server Components with "Last updated: August 8, 2026" and 7 structured sections each.

---

### 7.8 Frontend Feature Components (`frontend/components/`)

#### [`frontend/components/AppHeader.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/components/AppHeader.tsx)
- **Product Perspective**: Persistent top navigation (`Dashboard`, `Links`, `Docs`, `Demo`, conditional `Admin`), GitHub star badge, responsive mobile nav bar, and user account popover dialog.
- **Low-Level Implementation**: Client component using `useAuth()`, `usePathname()`, `useRouter()`, `<Dialog>` for profile/settings/logout. Returns `null` when `!user`.
- **Problems & Solutions**: In mobile nav (`sm:hidden`), `/links` is labeled `"My Links"` while desktop says `"Links"`, and `DashboardContent` uses `"use client"` so `<AppHeader />` isn't shown on `/docs` or `/demo` for logged-out visitors.

#### [`frontend/components/FileDropzone.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/components/FileDropzone.tsx)
- **Product Perspective**: Primary upload interaction zone supporting drag-and-drop or file picker, live progress percentage, and automatic resume indicator.
- **Low-Level Implementation**: Checks `uploadSessionStore` to show `"Resuming previous upload..."`, invokes `uploadFileChunked(file, setProgress, folderId)`, refreshes parent folder via `onUploadComplete`.
- **Problems & Solutions**:
  1. Line 200: `message.startsWith("error")` checks for lowercase `"error"`, so backend errors like `"File type not allowed"` render with the **success checkmark SVG** instead of the error icon! Track `isError` state explicitly.
  2. Only handles `e.dataTransfer.files[0]` (single file at a time; blocks concurrent drops while `uploading` is true).

#### [`frontend/components/CreateFolderDialog.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/components/CreateFolderDialog.tsx)
- **Product Perspective**: Modal dialog to create nested folders inside the current directory.
- **Low-Level Implementation**: Controlled `<Dialog>` sending `POST /folders` with `{ name, parentFolderId }`, supports `Enter` key submit and resets state on close.

#### [`frontend/components/FileRowActions.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/components/FileRowActions.tsx)
- **Product Perspective**: Row-level `Move` and `Delete` actions with destructive confirmation (`AlertDialog`).
- **Low-Level Implementation**: `Move` fetches `GET /folders` (root folders only!) and calls `PATCH /folders/files/:id/move`; `Delete` calls `DELETE /files/:id`.
- **Problems & Solutions**: `loadRootFolders` only queries root folders (`GET /folders`), so users cannot move files into nested subfolders via this modal (though drag-and-drop works within the current folder). Also lacks a `Download` button directly on the row.

#### [`frontend/components/FilePreviewDialog.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/components/FilePreviewDialog.tsx)
- **Product Perspective**: In-browser preview modal for images and PDFs (with fallback "Open file" link for unsupported types like `.zip` or `.mp4`).
- **Low-Level Implementation**: Calls `GET /files/:id/download` for a signed URL and renders `<img>` for `image/*`, `<iframe>` for `application/pdf`, or a fallback card.
- **Problems & Solutions**: **Major bug**: `loadPreview()` is only called inside `handleOpenChange(true)`, never in a `useEffect` when mounted with `open={true}` from `DashboardContent.tsx` — previews stay blank! Add `useEffect` on `[open, fileId]`. Also, `<video>` support could easily be added for `video/mp4`.

#### [`frontend/components/ShareModal.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/components/ShareModal.tsx)
- **Product Perspective**: Unified sharing modal combining link generation (password + expiration) and named-user access grants.
- **Low-Level Implementation**: Two-tab `<Dialog>`:
  - `Share Link` tab: `POST /files/:fileId/share` with `{ visibility: "PUBLIC", password, expiresAt }`, displays copyable URL.
  - `Specific People` tab (`AccessGrantSection`): calls `GET /files/:fileId/access` on mount, `POST /files/:fileId/access` with hardcoded `permission: "DOWNLOAD"`, and `DELETE /files/:fileId/access/:userId`.
- **Problems & Solutions**:
  1. **Broken "Specific People" tab**: `GET /files/:fileId/access` does not exist on the backend (`404` on modal open).
  2. **Missing backend capabilities in UI**: Backend supports `visibility: "PRIVATE"`, `maxDownloads`, `recipientEmail`, and `permission: "VIEW" | "DOWNLOAD" | "EDIT"`, none of which are exposed as inputs in `ShareModal`.
  3. `copyLink()` gives no toast feedback (`sonner` isn't wired here).

#### [`frontend/components/GithubStarButton.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/components/GithubStarButton.tsx)
- **Product Perspective**: Open-source social proof CTA linking to `https://github.com/Mohitkumar2217/CouldShary`.
- **Low-Level Implementation**: Fetches live `stargazers_count` from GitHub REST API on mount.
- **Problems & Solutions**: Unauthenticated GitHub API requests are rate-limited to 60/hour per IP (handled gracefully via `.catch(() => setStars(null))`).

---

### 7.9 Frontend UI Primitives & Public Assets (`frontend/components/ui/` & `frontend/public/`)

#### `frontend/components/ui/*.tsx` (8 files)
Generated shadcn `base-nova` wrappers over `@base-ui/react` primitives and Tailwind CSS v4:
- [`alert-dialog.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/components/ui/alert-dialog.tsx) — accessible destructive confirmation modal (`@base-ui/react/alert-dialog`).
- [`button.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/components/ui/button.tsx) — CVA-styled button (`default`, `outline`, `secondary`, `ghost`, `destructive`, `link`; sizes `xs`–`lg`, `icon*`).
- [`checkbox.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/components/ui/checkbox.tsx) — `@base-ui/react/checkbox` with `CheckIcon`.
- [`dialog.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/components/ui/dialog.tsx) — `@base-ui/react/dialog` with optional close button and backdrop blur.
- [`input.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/components/ui/input.tsx) — styled `<input>` forwarder.
- [`label.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/components/ui/label.tsx) — accessible form label.
- [`sonner.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/components/ui/sonner.tsx) — themed `Sonner` toast wrapper with Lucide status icons.
- [`tabs.tsx`](file:///d:/5. MainProjects/CouldShary/frontend/components/ui/tabs.tsx) — `@base-ui/react/tabs` (`default` and `line` variants).

#### `frontend/app/favicon.ico` & `frontend/public/*.svg`
- `favicon.ico`: App browser icon.
- `file.svg`, `globe.svg`, `next.svg`, `vercel.svg`, `window.svg`: Default `create-next-app` starter SVGs (currently unreferenced by application code).
