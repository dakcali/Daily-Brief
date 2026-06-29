# 🚀 Sabah Brifing — Kurulum Rehberi

## Genel Mimari

```
Sen (tarayıcı)  →  Netlify (frontend)  →  Vercel (proxy)  →  Anthropic API
                                                          →  Microsoft 365 MCP
```

API key sadece Vercel'de durur. Tarayıcı hiç görmez.

---

## ADIM 1 — GitHub'a Yükle (3 dk)

1. [github.com](https://github.com) → **New repository**
2. İsim: `sabah-brifing` → **Create repository**
3. Dosyaları yükle:
   - `api/chat.js` → backend proxy
   - `vercel.json` → Vercel config
   - `frontend/index.html` → UI

**Klasör yapısı şöyle olmalı:**
```
sabah-brifing/
├── api/
│   └── chat.js
├── frontend/
│   └── index.html
└── vercel.json
```

---

## ADIM 2 — Vercel'e Deploy Et (5 dk)

1. [vercel.com](https://vercel.com) → **Sign up with GitHub**
2. **Add New Project** → `sabah-brifing` reposunu seç
3. **Environment Variables** bölümüne git:
   - Key: `ANTHROPIC_API_KEY`
   - Value: Anthropic API key'in (`sk-ant-...`)
   - **Add** → **Deploy**
4. Deploy tamamlanınca URL alırsın:
   ```
   https://sabah-brifing-xxx.vercel.app
   ```
   👆 Bunu kopyala, lazım olacak.

> **API key nereden alınır?**
> [console.anthropic.com](https://console.anthropic.com) → API Keys → Create Key

---

## ADIM 3 — Netlify'a Frontend Yükle (2 dk)

1. [app.netlify.com/drop](https://app.netlify.com/drop) aç
2. `frontend/` klasörünü sürükle-bırak
3. URL alırsın:
   ```
   https://amazing-name-123.netlify.app
   ```

---

## ADIM 4 — Proxy URL'ini Bağla (30 sn)

1. Netlify URL'ini aç
2. Sarı banner'da **Vercel URL'ini** gir (ADIM 2'den)
3. **Kaydet & Bağlan** tıkla → hazır!

---

## ADIM 5 — Microsoft 365 Bağlantısı

Microsoft 365 MCP sunucusu `claude.ai` oturumun üzerinden çalışır.

Şu an bu bağlantı **sadece claude.ai'dan** çalışıyor. Standalone deploy'da
Outlook/mail özellikleri için iki seçenek var:

### Seçenek A — Claude.ai içinde kullan (hemen, kolay)
Bu HTML'i `claude.ai`'a artifact olarak yükle → Microsoft 365 otomatik bağlı.

### Seçenek B — Microsoft Graph API (tam standalone)
1. [portal.azure.com](https://portal.azure.com) → App registrations → New
2. Permission ekle: `Mail.Read`, `Calendars.Read`
3. Client ID + Secret → Vercel env variable olarak ekle
4. `api/chat.js`'e Graph API çağrısı entegre et (ihtiyaç olursa hazırlarım)

---

## Test Kontrol Listesi

- [ ] Vercel URL açılıyor mu? (`https://sabah-brifing-xxx.vercel.app/api/chat` → 405 döndürmeli)
- [ ] Netlify sayfası açılıyor mu?
- [ ] Proxy URL girildi mi?
- [ ] "Top 5 haber" çalışıyor mu? (web search testi)
- [ ] "Finans verileri" çalışıyor mu?
- [ ] Outlook sorusu yanıt veriyor mu?

---

## Sorun Giderme

| Sorun | Çözüm |
|-------|-------|
| `Failed to fetch` | Vercel URL yanlış veya deploy başarısız |
| `401 Unauthorized` | API key yanlış girilmiş |
| `CORS error` | `vercel.json` doğru yüklendi mi? |
| Outlook yanıt vermiyor | MCP bağlantısı claude.ai oturumu gerektiriyor |

---

## Opsiyonel: Özel Domain

Netlify → Domain settings → Add custom domain → `brifing.demir.com` gibi.

---

*Herhangi bir adımda takılırsan dosyaları Claude'a göster, düzeltelim.*
