# MongoDB Integration Guide

## 1. Environment variables

Create `.env.local` in the project root (Next.js will load it automatically) and add your connection string:

```bash
MONGODB_URI="mongodb+srv://username:password@cluster-url/db-name?retryWrites=true&w=majority"
# Optional but recommended for the new session tokens
AUTH_SESSION_SECRET="generate-a-long-random-string"

# Optional overrides for the built-in Agrisen admin account
ROOT_ADMIN_EMAIL="AgrisenAdmin@agrisen.com"
ROOT_ADMIN_PASSWORD="AgrisenAdmin1"
ROOT_ADMIN_NAME="Agrisen Admin"
```

Restart the dev server after changing environment variables.

## 2. Installing dependencies

The project now depends on:

- [`mongoose`](https://mongoosejs.com/) for talking to MongoDB
- [`bcryptjs`](https://github.com/dcodeIO/bcrypt.js) for hashing user passwords

Install everything with:

```bash
npm install --legacy-peer-deps
```

## 3. Connection helper

`lib/mongodb.ts` wraps the Mongoose connection and caches it during development so hot-reload does not open multiple connections. Only import this helper in server-side code (API routes, server actions, or other backend utilities).

```ts
import { connectToDatabase } from "@/lib/mongodb"
```

## 4. Data models

| Model | File | Purpose |
| --- | --- | --- |
| `UserModel` | `models/User.ts` | Accounts, roles, and subscription tier metadata. |
| `DiseaseModel` | `models/Disease.ts` | Knowledge base entries for plant diseases. |
| `ScanModel` | `models/Scan.ts` | Image scan submissions, ML results, and audit metadata. |

Each schema uses `timestamps` so `createdAt`/`updatedAt` are available automatically.

## 5. API routes

| Route | Methods | Description |
| --- | --- | --- |
| `/api/scans` | `GET`, `POST` | List scans or create a new scan request (status defaults to `pending`). |
| `/api/scans/:id` | `GET`, `PATCH` | Fetch a specific scan or update it with model output / processing status. |
| `/api/diseases` | `GET`, `POST` | Query disease entries or seed new ones for the knowledge base. |
| `/api/diseases/:slug` | `GET`, `PATCH`, `DELETE` | Manage individual disease entries by slug. |
| `/api/auth/register` | `POST` | Create a new user account (passwords hashed with bcrypt before storage). |
| `/api/auth/login` | `POST` | Validate credentials and return the sanitized user profile. |

All payloads are validated with Zod and return structured error responses.

## 6. Integrating the ML model

1. When a user uploads an image, call `POST /api/scans` and store the returned scan `id`.
2. Your ML service can poll `GET /api/scans?status=pending` or receive a webhook trigger from the app (to be added later).
3. Once the model finishes, call `PATCH /api/scans/:id` with fields such as:
   ```json
   {
     "status": "completed",
     "processedAt": "2025-09-16T12:34:56.000Z",
     "result": {
       "diseaseId": "existing-disease-objectid-or-null",
       "label": "Powdery mildew",
       "confidence": 0.92,
       "notes": "Detected on lower leaves",
       "secondaryFindings": [
         { "label": "Nutrient deficiency", "confidence": 0.35 }
       ]
     },
     "rawModelOutput": { "topK": [...] }
   }
   ```
4. If detection fails, set `status` to `failed` and populate `failureReason`.

## 7. Next steps / TODOs

- Hook the frontend upload flow to `POST /api/scans`.
- Decide how the ML service will access pending scans (queue, webhook, or polling).
- Add authentication / authorization so only trusted services can update scan results.
- Add background job processing if you want to offload long-running scans.
- When deploying, secure the auth routes (rate limiting, session tokens, etc.) and replace the localStorage-only session with a production-ready solution (NextAuth, JWT, or custom cookies).

## 8. Local testing workflow

1. Add `MONGODB_URI` to `.env.local` (e.g. `mongodb+srv://user:pass@cluster.mongodb.net/Agrisens?retryWrites=true&w=majority`) and restart `npm run dev`.
2. Open `http://localhost:3000/register`, create an account, then sign in on `/login`. (Registration now redirects back to the login screen so credentials can be confirmed immediately.) The auth provider calls `/api/auth/register`/`login` and stores the sanitized user payload in `localStorage`.
3. Go to `/diagnosis`, uploadรูป leaf, และกด **Analyze**. The page will:
   - `POST /api/scans` (status `pending`)
   - simulate model output, then `PATCH /api/scans/:id` with a completed result
   - refresh the history list below the analyzer
4. ตรวจผลใน Atlas ด้วย **Browse Collections** หรือ `mongosh` (`use Agrisens; db.scans.find().pretty()`); เอกสารใหม่จะอยู่ใน collection `scans`.
5. หากไม่ได้ล็อกอิน หน้า `/dashboard` และ `/diagnosis` จะแสดงปุ่มเชิญชวนให้เข้าสู่ระบบแทนข้อมูลส่วนตัว/ประวัติ เพื่อป้องกันการเรียก API โดยไม่มีสิทธิ์.

This scaffolding should keep the project ready while your teammate finalises the model.

## 9. Admin access workflow

- The login form is now shared between regular users and administrators. When the credentials match the built-in `AgrisenAdmin@agrisen.com / AgrisenAdmin1` account (or the overrides you set via env vars), the user is redirected to `/admin`.
- The admin console consumes a signed session token (generated at login) on every API call, so make sure `AUTH_SESSION_SECRET` stays the same while the dev server runs.
- From `/admin`, the primary administrator can promote or demote any user. The Agrisen admin account itself is protected from demotion to prevent accidental loss of access.
