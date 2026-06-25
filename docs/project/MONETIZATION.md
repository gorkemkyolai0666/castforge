# CastForge — Monetizasyon Stratejisi

## Kısa Vade (0–12 ay): Premium Abonelik Katmanları

| Plan | Fiyat | Limitler | Özellikler |
|------|-------|----------|------------|
| Ücretsiz | ₺0 | 3 oda, 10 toplantı/ay, 5 katılımcı | Temel toplantı planlama |
| Pro | ₺390/ay | Sınırsız oda, 100 toplantı/ay | Yorgunluk inbox, engagement heatmap |
| Business | ₺990/ay | Sınırsız | + AI özet, cascade radar |
| Enterprise | Özel | Sınırsız | + SSO, org analytics, API |

**Kod mimarisi:** `Organization.planTier`, `maxBoards`, `maxUsers`, `aiCredits` Prisma alanları ile zorlanır.

## Orta Vade (12–24 ay): Kullanım Bazlı Krediler

- **AI toplantı özeti kredisi:** Pro plan 50 kredi/ay, ek kredi ₺2/kredi
- **Kayıt depolama kredisi:** GB başına ₺15/ay
- **No-show hatırlatma SMS kredisi:** ₺0.50/SMS

**Kod mimarisi:** `Organization.aiCredits`, `settings/add-credits` endpoint, kredi düşüm middleware.

## Uzun Vade (24+ ay): Kurumsal Lisanslama

- Çoklu organizasyon yönetimi
- SSO (SAML/OIDC) entegrasyonu
- Org-wide engagement analytics lisansı
- Veri dışa aktarma ve compliance raporlama API'si

## Harici Entegrasyon Noktaları

| Servis | Amaç | `.env` Anahtarı |
|--------|------|-----------------|
| Stripe / iyzico | Ödeme | `STRIPE_SECRET_KEY`, `IYZICO_API_KEY` |
| Google Calendar | Takvim sync | `GOOGLE_CALENDAR_CLIENT_ID` |
| Zoom API | Migrasyon | `ZOOM_CLIENT_ID` |
| OpenAI | AI özet | `OPENAI_API_KEY` |
| Twilio | SMS hatırlatma | `TWILIO_ACCOUNT_SID` |
