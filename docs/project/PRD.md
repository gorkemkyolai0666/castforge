# CastForge — Ürün Gereksinimleri Dokümanı (PRD)

## Ürün Özeti

**CastForge**, Zoom ve Google Meet'in evrimsel varyantıdır: remote-first ekipler için akıllı video toplantı operasyon platformu. Üç kritik mutasyon — toplantı yorgunluğu inbox, katılım engagement heatmap ve kayıt cascade radar — ile senkron video workflow'unu dönüştürür.

## Problem

Remote ekipler günde ortalama 3.2 saat gereksiz toplantıda kaybediyor. Zoom ve Meet katılım analitiğini yüzeysel sunuyor; kayıt silme downstream referansları kırıyor.

## Hedef Kullanıcılar

- 5–50 kişilik yazılım ve ürün ekipleri
- Ajans ve danışmanlık operasyonları
- Creator ve eğitim ekipleri
- Prosumer toplantı operatörleri

## Tasarım Yönü

**Warm Pearl White & Royal Violet** — Premium light glassmorphism tema. Ana arka plan `#FAF8FF`, yüzey `#FFFFFF`, marka vurgusu `#7C3AED`. Önceki projelerden (Midnight Navy, Obsidian Teal, Rose Quartz) radikal farklılık.

## Temel Özellikler

1. **Toplantı Odaları (Boards):** Standup, Demo, All-Hands oda yönetimi
2. **Toplantılar (Issues):** Planlama, katılımcı, süre, kayıt durumu
3. **Toplantı Serileri (Sprints):** Tekrarlayan toplantı döngüleri
4. **Toplantı Yorgunluğu Inbox:** Çakışma ve tekrar tespiti
5. **Engagement Isı Haritası:** Katılımcı × toplantı grid analitiği
6. **Kayıt Cascade Radarı:** Kayıt referans etki grafiği
7. **Toplantı İnceleme Seremonileri:** Retrospective, standup, planning
8. **Monetizasyon Kapıları:** Plan tier limitleri
9. **KVKK Denetim İzi:** Audit log kasası

## Teknik Stack

- Backend: NestJS, Prisma, PostgreSQL (port 5205)
- Frontend: Next.js App Router, Tailwind, shadcn/ui (port 4205)
- Deploy: Railway (backend) + Vercel (frontend)

## Demo

- E-posta: `demo@castforge.com.tr`
- Şifre: `demo123456`

## Başarı Metrikleri

- Haftalık aktif ekip: 2.500 (Yıl 1)
- Ortalama toplantı süresi azalması: %35
- Pro dönüşüm oranı: %8
- NPS: 45+

## Go-to-Market

Product Hunt lansmanı, remote çalışma toplulukları, Zoom geçiş karşılaştırma içeriği, Türkçe onboarding.
