# CastForge — Mimari

## Genel Bakış

CastForge, NestJS backend + Next.js frontend + PostgreSQL (Prisma) ile çalışan çok kiracılı video toplantı intelligence platformudur. Zoom/Google Meet DNA'sını korurken üç evrimsel mutasyon sunar.

## Backend Modülleri

| Modül | Açıklama | API Prefix |
|-------|----------|------------|
| auth | JWT kimlik doğrulama | `/api/auth` |
| boards | Toplantı odaları | `/api/boards` |
| sprints | Toplantı serileri | `/api/sprints` |
| issues | Toplantılar | `/api/issues` |
| triage | Toplantı yorgunluğu inbox | `/api/triage` |
| cycle-analytics | Engagement heatmap | `/api/cycle-analytics` |
| dependencies | Kayıt cascade radar | `/api/dependencies` |
| ceremonies | Toplantı inceleme seremonileri | `/api/ceremonies` |
| organizations | Org & plan tier | `/api/organizations` |
| settings | Kredi & billing | `/api/settings` |
| dashboard | KPI özet | `/api/dashboard` |

## Auth HTTP Status

- `POST /api/auth/login` → 200
- `POST /api/auth/register` → 201

## Frontend Yapısı

- `layout.tsx` — Global light theme, Stitch font tokens
- `dashboard/layout.tsx` — `StitchAppShell` persistent sidebar
- `/dashboard` — Workspace (StitchContent)
- `/dashboard/triage` — Yorgunluk inbox (API-driven)
- `/dashboard/cycle-heatmap` — Engagement analytics (Stitch)
- `/dashboard/dependencies` — Cascade radar (API-driven)
- `/dashboard/settings` — Team & billing (Stitch)

## Veritabanı İlişkileri

```
Organization → TeamMember → User
Organization → Board (Oda) → Column → Issue (Toplantı)
Board → Sprint (Seri) → Issue
Issue → Comment, Label, Dependency
Organization → TriageRule, Ceremony, AuditLog
```

## Port Yapılandırması

- Backend dev: 5205
- Frontend dev: 4205
- Railway production PORT: 8080
- CORS: wildcard `*` (main.ts)

## Stitch Pipeline

- Design system: `docs/project/STITCH_DESIGN_SYSTEM.json`
- Config: `docs/project/stitch-frontend.config.json`
- Shell: `frontend/src/stitch-screens/stitch-shell.html.ts`
- Theme: Warm Pearl White & Royal Violet (LIGHT)

## Demo

- E-posta: demo@castforge.com.tr
- Şifre: demo123456
