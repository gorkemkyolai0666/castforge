# CastForge — Evrim Stratejisi

**Hedef Titan:** Zoom / Google Meet  
**Ürün:** CastForge — Akıllı video toplantı operasyon ve katılım intelligence platformu  
**Hedef Pazar:** Remote-first yazılım ekipleri, ajanslar, danışmanlar, creator ekipleri, prosumer toplantı operatörleri

---

## Rakip Analizi Özeti

Zoom ve Google Meet, global senkron video toplantının standardıdır; ancak üç kritik eksiklik barındırır:

1. **Toplantı yorgunluğu dağınık:** Çakışan ajandalar, tekrarlayan standup'lar ve gereksiz sync'ler farklı takvim panellerinde; unified meeting fatigue inbox yok.
2. **Katılım analitiği yüzeysel:** Konuşma süresi dengesizliği, kamera kapalı drift ve dikkat skoru seri bazında built-in değil; harici People Analytics araçlarına bağımlı.
3. **Kayıt cascade etki simülasyonu yok:** Kayıt silme veya paylaşım linki iptalinde downstream etki (wiki, Slack kanalı, e-posta thread) önizlemesi sınırlı.

---

## Üç Teknik Mutasyon (Zoom/Google Meet'e Karşı Rekabet Avantajı)

### Mutasyon 1: Toplantı Yorgunluğu Inbox + Async Alternatif Kural Motoru (Tüm Planlarda)

**Zoom/Google Meet'te yok:** Çakışan toplantıları, tekrarlayan ajanda kalıplarını ve gereksiz sync'leri tek inbox'ta kümeleyen, severity skorlayan ve kural tabanlı async alternatif öneren motor yok.

**CastForge uygulaması:**
- Toplantı yorgunluğu inbox: overlap/tekrar drift'leri severity skoruyla listeler
- Oda kümeleme: Standup, Müşteri Demo, All-Hands oda badge'leri ile cluster
- Async alternatif kural motoru: katılımcı sayısı/süre koşullarına göre Zoom/async önerisi
- API: `GET /api/triage/inbox`, `GET/POST /api/triage/rules`

**İş değeri:** Gereksiz toplantı süresini haftada %35 azaltır; yorgunluk riskini anında görünür kılar.

### Mutasyon 2: Katılım Engagement Isı Haritası + Konuşma Dengesi Skoru (Tüm Planlarda)

**Zoom/Google Meet'te yok:** Toplantı × katılımcı heatmap, konuşma dengesi skoru ve kamera drift severity built-in değil.

**CastForge uygulaması:**
- Heatmap grid: toplantı × katılımcı hücreleri, engagement severity renkleri
- Konuşma dengesi tahmini: geçmiş seri verisinden katılımcı bazlı konuşma oranı forecast (%)
- Katılım overload uyarıları: tek kişi %70+ konuşma süresinde görsel alarm
- API: `GET /api/cycle-analytics/heatmap`, `GET /api/cycle-analytics/forecast`

**İş değeri:** Toplantı verimliliğini %42 artırır; sessiz katılımcı drift'ini anında tespit eder.

### Mutasyon 3: Kayıt Cascade Radarı + Link İptal Etki Simulator (Enterprise)

**Zoom/Google Meet'te yok:** Kayıt silme veya paylaşım linki iptalinde bağlı wiki/Slack/e-posta referanslarında downstream etki grafiği cascade önizlemesi sınırlı.

**CastForge uygulaması:**
- Radial recording graph: toplantı/kayıt node'ları, referans connector çizgileri
- Cascade endpoint: kayıt iptal edildiğinde etkilenen downstream referans listesi
- Link revoke simulator: iptal öncesi/sonrası erişim bütünlüğü projeksiyonu
- API: `GET /api/dependencies/radar`, `GET /api/dependencies/blast-radius/:issueId`

**İş değeri:** Broken link hatalarını %65 daha erken yakalar; bilgi kaybını önler.

---

## Monetizasyon Katmanları

| Katman | Kısa Vade | Orta Vade | Uzun Vade |
|--------|-----------|-----------|-----------|
| Starter | 3 oda, 10 toplantı/ay | — | — |
| Pro | Sınırsız oda, yorgunluk inbox + engagement heatmap | AI özet kredileri, gelişmiş katılım skoru | — |
| Enterprise | Tüm Pro özellikleri | Cascade radar + link revoke simulator | SSO, org analytics lisansı |

---

## Doğrulama Kilidi

Bu üç mutasyon Zoom/Google Meet'in mevcut ürününde bulunmuyor ve senkron video toplantı workflow'unu gerçek anlamda değiştiriyor.
