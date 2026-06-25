# CastForge — Deployment

## Gerekli Organizasyon Secrets (GitHub Actions)

Repository-level secret kullanımı yasaktır. Aşağıdakiler org düzeyinde tanımlanmalıdır:

| Secret | Amaç |
|--------|------|
| `GH_PAT` | GitHub repo oluşturma & sync |
| `RAILWAY_API_TOKEN` | Railway PostgreSQL + backend |
| `VERCEL_TOKEN` | Vercel frontend deploy |
| `JWT_SECRET` | Production JWT imzalama |

## Railway (Backend)

```bash
cd project-artifacts/castforge
bash scripts/provision-railway.sh backend/.railway/config.json
```

- Procfile: `web: npm run deploy`
- Env: `DATABASE_URL`, `JWT_SECRET`, `PORT=8080`, `FRONTEND_URL=https://castforge.vercel.app`

## Vercel (Frontend)

```bash
npx ts-node scripts/provision-vercel.ts castforge
```

- framework: nextjs
- rootDirectory: frontend
- `NEXT_PUBLIC_API_URL=https://castforge-backend-production.up.railway.app/api`

## Beklenen Production URL'ler

- Frontend: https://castforge.vercel.app
- Backend: https://castforge-backend-production.up.railway.app/api

## Yerel Geliştirme

```bash
# Backend
cd backend && npm install --legacy-peer-deps
npm run build && npm run start:prod

# Frontend
cd frontend && npm install && npm run dev
```

## `.env.example` Aktivasyon Notları

Production için sağlanması gereken credential'lar:
- `STRIPE_SECRET_KEY` / `IYZICO_API_KEY` — ödeme
- `OPENAI_API_KEY` — AI toplantı özeti
- `GOOGLE_CALENDAR_CLIENT_ID` — takvim sync
- `TWILIO_ACCOUNT_SID` — SMS hatırlatma
