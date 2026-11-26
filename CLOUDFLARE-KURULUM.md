# Cloudflare Pages ile yayınlama — evet, olur. Hatta daha iyi.

**Kısa cevap: evet, kurabiliriz.** Üstelik proje **zaten Cloudflare'e hazır** — dosyalar
0.2.9'dan beri duruyor, hiçbir şey yazmam gerekmiyor.

---

## Neden mantıklı

| | Vercel (ücretsiz) | Cloudflare Pages (ücretsiz) |
|---|---|---|
| Bant genişliği | 100 GB/ay | **sınırsız** |
| Build | ayda 100 | **ayda 500** |
| Ticari kullanım | ücretli plan ister | **serbest** |
| Süre dolması | yaşadın | yok |
| Türkiye'den hız | iyi | **çok iyi** (Cloudflare POP İstanbul) |
| SPA yönlendirme | `vercel.json` | `_redirects` (tek satır) |

Vercel'de yaşadığın "süre doldu" sorunu Cloudflare'de **yok**. Büfe ölçeğinde bir site için
ücretsiz plan fazlasıyla yeter.

---

## Projede zaten hazır olanlar

| Dosya | Ne işe yarıyor |
|---|---|
| `functions/api/veresiye/[name].js` | Cloudflare proxy — **köşeli parantez Cloudflare'de ÇALIŞIYOR** |
| `public/_headers` | CSP + güvenlik başlıkları |
| `wrangler.toml` | Proje adı `sd-veresiye`, çıktı `./dist` |
| `public/sw.js` | Servis çalışanı (önbellek) |

**Önemli:** Vercel'de sorun çıkaran `[function].ts` yapısı Cloudflare'de sorun değil.
Cloudflare dinamik dosya adını destekliyor. Yani `api/veresiye.ts` + 3 rewrite hilesine
gerek yok.

---

## Eksik tek şey: SPA yönlendirme

`/admin` adresi doğrudan açıldığında Cloudflare 404 verir (Vercel `vercel.json` ile
hallediyordu). Çözüm `public/_redirects` dosyası:

```
/admin        /index.html   200
/admin/       /index.html   200
/*            /index.html   200
```

Bunu ben ekleyeceğim, senin bir şey yapmana gerek yok.

---

## Kurulum — 2 dakika

### 1. Cloudflare hesabı
[dash.cloudflare.com/sign-up](https://dash.cloudflare.com/sign-up) — ücretsiz, kart istemez.

### 2. Pages projesi oluştur
Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**

- GitHub bağla → `ybak4987-creator/SD-Veresiye` seç
- **Project name:** `sd-veresiye`
- **Production branch:** `main`
- **Framework preset:** `Vite`
- **Build command:** `npm run build`
- **Build output directory:** `dist`

### 3. Kaydet ve bekle
İlk build 1-2 dakika. Sonunda `sd-veresiye.pages.dev` adresi verir.

### 4. Kontrol
```
https://sd-veresiye.pages.dev/api/veresiye/health
```
`success: true` görmelisin.

---

## Ne değişecek, ne değişmeyecek

**Değişmeyecek:**
- Aynı kod, aynı arayüz, aynı özellikler
- Aynı Supabase, aynı Edge Function'lar
- Aynı güvenlik (CSP, noindex, HSTS)
- Veritabanı izinleri işi **aynen** devam eder — o ayrı bir sorun

**Değişecek:**
- Domain: `xxx.vercel.app` → `sd-veresiye.pages.dev`
- QR kodlar yeni adresi gösterecek (henüz dağıtmadın, sorun yok)

---

## Dikkat edilecek 3 şey

### 1. `_headers` Functions yanıtlarını kapsamaz
CSP `_headers`'ta tanımlı ama `/api/veresiye/*` yanıtları **Pages Functions**'tan geliyor.
Bu projede fonksiyon sadece JSON döndürüyor (HTML/CSS/JS değil), o yüzden sorun yok.
Yine de fonksiyon `nosniff` ve `no-store` başlıklarını kendi ayarlıyor — kontrol ettim, var.

### 2. `wrangler.toml` proje adı eşleşmeli
`name = "sd-veresiye"` — Pages'te oluşturacağın proje adıyla **birebir aynı** olmalı.
Güncelledim.

### 3. Türkiye'de DNS gecikmesi
Cloudflare Pages adresi `.pages.dev` — Türkiye'den bazen ilk istekte yavaş olabilir.
Kendi alan adını (`veresiye.silopidijital.com` gibi) bağlarsan çok daha hızlı olur.
Alan adı varsa 5 dakikada bağlanır.

---

## Benim önerim

**Cloudflare'e geç.** Sebepler:
1. Vercel'de süre sorunu yaşadın, Cloudflare'de yaşamazsın
2. Proje zaten hazır — 2 dakikalık iş
3. Türkiye'den hızlı
4. Ücretsiz plan ticari kullanıma açık

**Ama** Vercel'i de bırakmak zorunda değilsin. İkisini **aynı anda** kurabilirsin —
ikisi de aynı GitHub reposunu izler. Biri patlarsa diğeri çalışır. Yedeklilik bedava.

---

## Sıra

1. Ben `_redirects` dosyasını ekleyip paketi hazırlayayım — **tamam**
2. Sen Cloudflare hesabı aç, Pages projesini GitHub'a bağla
3. Build bitince `health` uçunu birlikte kontrol ederiz

Bu arada **veritabanı işi beklemiyor** — o ayrı bir iş, Cloudflare kararından bağımsız.
