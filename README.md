# Hakan On Road — Motovlog Sitesi

`hakanonroad` Worker'ının kaynak kodu. Site tamamen statik: `public/` klasöründeki    dosyalar yayınlanır.

## Dosyalar

| Dosya | İçerik |
| --- | --- |
| `public/index.html` | Sayfa yapısı ve tüm yazılar |
| `public/styles.css` | Renkler, yazı tipleri, düzen |
| `public/script.js` | Mobil menü, kaydırma animasyonları |
| `wrangler.jsonc` | Cloudflare yapılandırması (Worker adı + yayınlanacak klasör) |

## GitHub üzerinden düzenleme

1. GitHub'da `public/index.html` dosyasını aç.
2. Sağ üstteki **kalem** (Edit) simgesine bas.
3. Metni değiştir.
4. **Commit changes** → **Commit changes**.
5. Cloudflare otomatik olarak yeni sürümü yayınlar (1-2 dakika).

Aynı yöntem `styles.css` ve `script.js` için de geçerli.

## Sık yapılan değişiklikler

- **Başlık / slogan:** `index.html` içinde `<h1>` etiketi.
- **Hakkımda yazısı:** `#hakkimda` bölümündeki `<p>` paragrafları.
- **Rotalar:** `#rotalar` bölümündeki `<article class="route">` kartları.
- **Ekipman listesi:** `#ekipman` bölümündeki `<ul class="gear">`.
- **E-posta adresi:** `mailto:` ile başlayan bağlantı.
- **Renkler:** `styles.css` en üstteki `:root` değişkenleri (`--accent` turuncu).

## Yerel geliştirme (isteğe bağlı)





```bash
npm install -g wrangler
wrangler dev      # http://localhost:8787
wrangler deploy   # yayına al
```

