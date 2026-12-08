# Portfolio — Version 2 (Katalog)

Projeleri numaralı bir katalog gibi sunan, büyüyen bir ürün ekosisteminin giriş kapısı olarak tasarlanmış kişisel portfolyo.

> **Not:** Bu depo, portfolyonun **alternatif tasarımıdır (v2 "Katalog")**. Canlı site **v1** tasarımını kullanmaya devam ediyor; bu sürüm yayında değildir.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/hero-light.webp" alt="Ana sayfa ilk ekranı, açık tema" /></td>
    <td width="50%"><img src="docs/screenshots/hero-dark.webp" alt="Ana sayfa ilk ekranı, koyu tema" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Açık tema</sub></td>
    <td align="center"><sub>Koyu tema</sub></td>
  </tr>
</table>

**Türkçe** · [English](#english)

---

## İçindekiler

- [Tasarım yönü](#tasarım-yönü)
- [Ekran görüntüleri](#ekran-görüntüleri)
- [Özellikler](#özellikler)
- [Teknoloji](#teknoloji)
- [Lighthouse](#lighthouse)
- [Yerelde çalıştırma](#yerelde-çalıştırma)
- [Proje yapısı](#proje-yapısı)
- [English](#english)

## Tasarım yönü

"Katalog", sakin ve sade bir dil kullanır: soğuk gri kâğıt zemin üzerinde kobalt mürekkep. Uygulama kabuğu (yan menü, alt menü, dashboard başlığı) yok; sayfa tek bir içerik kenarına hizalı, bölümler yalnızca boşlukla ayrılır. Ayrıntılı kurallar: [`DESIGN.md`](DESIGN.md).

### Palet — "cool-grey-cobalt"

Değerler yalnızca [`styles/tokens.css`](styles/tokens.css) içinde tanımlıdır; bileşenler anlamsal token'lar kullanır (`bg-bg`, `text-fg`, `bg-accent` …).

| Token | Açık tema | Koyu tema |
|---|---|---|
| `--bg` (zemin) | <img src="docs/palette/eef0f3.svg" width="14" height="14" /> `#eef0f3` | <img src="docs/palette/0b0c0e.svg" width="14" height="14" /> `#0b0c0e` |
| `--surface` | <img src="docs/palette/f7f8fa.svg" width="14" height="14" /> `#f7f8fa` | <img src="docs/palette/121418.svg" width="14" height="14" /> `#121418` |
| `--elevated` | <img src="docs/palette/ffffff.svg" width="14" height="14" /> `#ffffff` | <img src="docs/palette/17191d.svg" width="14" height="14" /> `#17191d` |
| `--border` | <img src="docs/palette/d5d9e0.svg" width="14" height="14" /> `#d5d9e0` | <img src="docs/palette/262a31.svg" width="14" height="14" /> `#262a31` |
| `--fg` (metin) | <img src="docs/palette/0b0c0e.svg" width="14" height="14" /> `#0b0c0e` | <img src="docs/palette/eef0f3.svg" width="14" height="14" /> `#eef0f3` |
| `--fg-muted` | <img src="docs/palette/4f5663.svg" width="14" height="14" /> `#4f5663` | <img src="docs/palette/9aa1ad.svg" width="14" height="14" /> `#9aa1ad` |
| `--accent` (kobalt dolgu) | <img src="docs/palette/1f2de6.svg" width="14" height="14" /> `#1f2de6` | <img src="docs/palette/3355f5.svg" width="14" height="14" /> `#3355f5` |
| `--accent-text` (link) | <img src="docs/palette/1f2de6.svg" width="14" height="14" /> `#1f2de6` | <img src="docs/palette/7aa2ff.svg" width="14" height="14" /> `#7aa2ff` |

Kobalt bir **dolgu** rengidir (birincil buton, aktif işaretler); zemin üzerindeki metin ve linkler `--accent-text` kullanır. Mor/lavanta tonu kullanılmaz. Yarıçap ölçeği keskindir: chip 4, kontrol 6, kart 8, çerçeve 12 px.

### Tipografi

- **Manrope** — başlıklar (500), gövde (400), buton ve etiketler (600).
- **JetBrains Mono** — künye, numaralar ve etiketler.
- İkisi de `next/font` ile self-host edilir (`latin-ext` dahil, Türkçe karakterler için); çalışma anında Google'a istek gitmez.

### Gezinme

- Üstte tek, sabit, opak 64 px çubuk: solda isim, ortada bölümler (≥1024 px; aktif bölüm 2 px kobalt alt çizgiyle işaretlenir), sağda dil, tema, paylaş/QR ve CV.
- 1024 px altında menü düğmesi **tam ekran** bir menü açar: bölümler + ürünler (FD Portföy, Lotlist'in altında iç içe).

### Bölümler

Ana sayfa sırası: **hero → öne çıkanlar → ürünler ve projeler → ne yapıyorum → deneyim → hakkımda**; **iletişim** her sayfanın kapanışıdır (iletişim bilgileri + QR kartı).

- **Öne çıkanlar** sayfanın tek "moment"idir: geniş ekranda sahne sabitlenir, adımlar kaydırdıkça sırayla açılır ve sağdaki tek çerçeve görsel değiştirir. Dar ekranda, JS olmadan veya azaltılmış harekette her adım statik bir satırdır.
- **Ürünler ve projeler** numaralı bir katalog listesidir; sonunda ürün adı vermeyen bir "Yakında" satırı bulunur.
- **Proje detay sayfası:** başlık, rozetler ve teknoloji etiketleri, ardından geniş ana görsel ve "şartname" satırları (genel bakış, problem / çözüm, öne çıkanlar, teknoloji, linkler), önceki / sonraki proje kartları.
- Ürün görselleri gerçek ekran görüntüleri ya da markasız, sahte verili **"Temsilî arayüz"** mockup'larıdır.

## Ekran görüntüleri

Görüntüler 1440 px (masaüstü) ve 390 px (mobil) genişlikte, üretim derlemesinden alınmıştır. Tam sayfa görüntülerde "öne çıkanlar" bölümü statik (azaltılmış hareket) hâliyle görünür.

### Ana sayfa

<table>
  <tr>
    <th>Açık tema</th>
    <th>Koyu tema</th>
    <th>English</th>
  </tr>
  <tr>
    <td valign="top"><a href="docs/screenshots/home-light.webp"><img src="docs/screenshots/home-light.webp" alt="Ana sayfa, tam sayfa, açık tema" /></a></td>
    <td valign="top"><a href="docs/screenshots/home-dark.webp"><img src="docs/screenshots/home-dark.webp" alt="Ana sayfa, tam sayfa, koyu tema" /></a></td>
    <td valign="top"><a href="docs/screenshots/home-en.webp"><img src="docs/screenshots/home-en.webp" alt="English home page, full page" /></a></td>
  </tr>
</table>

### Proje sayfaları

<table>
  <tr>
    <th>Lotlist</th>
    <th>Lotlist (koyu)</th>
    <th>FD Portföy</th>
  </tr>
  <tr>
    <td valign="top"><a href="docs/screenshots/project-lotlist.webp"><img src="docs/screenshots/project-lotlist.webp" alt="Lotlist proje sayfası" /></a></td>
    <td valign="top"><a href="docs/screenshots/project-lotlist-dark.webp"><img src="docs/screenshots/project-lotlist-dark.webp" alt="Lotlist proje sayfası, koyu tema" /></a></td>
    <td valign="top"><a href="docs/screenshots/project-fd-portfoy.webp"><img src="docs/screenshots/project-fd-portfoy.webp" alt="FD Portföy proje sayfası" /></a></td>
  </tr>
  <tr>
    <th>Shorts Factory</th>
    <th>Deskling</th>
    <th>Sinema</th>
  </tr>
  <tr>
    <td valign="top"><a href="docs/screenshots/project-shorts-factory.webp"><img src="docs/screenshots/project-shorts-factory.webp" alt="Shorts Factory proje sayfası" /></a></td>
    <td valign="top"><a href="docs/screenshots/project-deskling.webp"><img src="docs/screenshots/project-deskling.webp" alt="Deskling proje sayfası" /></a></td>
    <td valign="top"><a href="docs/screenshots/project-sinema.webp"><img src="docs/screenshots/project-sinema.webp" alt="Sinema proje sayfası" /></a></td>
  </tr>
  <tr>
    <th>Kurumsal Çalışan Portalı</th>
    <th>Masraf Onay</th>
    <th>Mac Bakım</th>
  </tr>
  <tr>
    <td valign="top"><a href="docs/screenshots/project-kurumsal-portal.webp"><img src="docs/screenshots/project-kurumsal-portal.webp" alt="Kurumsal Çalışan Portalı proje sayfası" /></a></td>
    <td valign="top"><a href="docs/screenshots/project-masraf-onay.webp"><img src="docs/screenshots/project-masraf-onay.webp" alt="Masraf Onay proje sayfası" /></a></td>
    <td valign="top"><a href="docs/screenshots/project-mac-bakim.webp"><img src="docs/screenshots/project-mac-bakim.webp" alt="Mac Bakım proje sayfası" /></a></td>
  </tr>
  <tr>
    <th>Asistan-App</th>
    <th></th>
    <th></th>
  </tr>
  <tr>
    <td valign="top"><a href="docs/screenshots/project-asistan-app.webp"><img src="docs/screenshots/project-asistan-app.webp" alt="Asistan-App proje sayfası" /></a></td>
    <td></td>
    <td></td>
  </tr>
</table>

### Mobil (390 px)

<table>
  <tr>
    <th>Ana sayfa (açık)</th>
    <th>Ana sayfa (koyu)</th>
    <th>Menü</th>
    <th>Proje: Lotlist</th>
  </tr>
  <tr>
    <td valign="top"><a href="docs/screenshots/mobile-home-light.webp"><img src="docs/screenshots/mobile-home-light.webp" alt="Mobil ana sayfa, açık tema" /></a></td>
    <td valign="top"><a href="docs/screenshots/mobile-home-dark.webp"><img src="docs/screenshots/mobile-home-dark.webp" alt="Mobil ana sayfa, koyu tema" /></a></td>
    <td valign="top"><a href="docs/screenshots/mobile-menu.webp"><img src="docs/screenshots/mobile-menu.webp" alt="Mobil tam ekran menü" /></a></td>
    <td valign="top"><a href="docs/screenshots/mobile-project-lotlist.webp"><img src="docs/screenshots/mobile-project-lotlist.webp" alt="Mobil Lotlist proje sayfası" /></a></td>
  </tr>
</table>

## Özellikler

- **TR / EN** — `next-intl`; Türkçe varsayılandır ve öneksizdir (`/`, `/projects/lotlist`), İngilizce `/en` altındadır. Tarayıcı diline göre otomatik yönlendirme yapılmaz.
- **Açık / koyu tema** — `next-themes` ile `data-theme`; işletim sistemini izler, ziyaretçi seçim yaparsa seçimi kalır. Tema değişiminde geçiş animasyonu ve yanıp sönme yok.
- **Azaltılmış hareket** — `prefers-reduced-motion` açıkken hareket yok; sabitlenen "öne çıkanlar" sahnesi statik satırlara döner. İçerik JS olmadan da görünür.
- **QR ve paylaşım** — sitenin adresini taşıyan QR kodu derleme öncesinde üretilir (`prebuild`); paylaş penceresinden link kopyalanabilir, QR PNG/SVG olarak indirilebilir.
- **CV** — TR ve EN PDF özgeçmiş (`public/cv/`), `cv/` altındaki şablon ve verilerden `npm run cv` ile yeniden üretilebilir.
- **OG görselleri** — her dil ve her proje için dinamik Open Graph görseli; ayrıca `sitemap.xml`, `robots.txt` ve hreflang/canonical meta verileri.
- **Güvenlik başlıkları** — tüm rotalarda `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `X-Frame-Options: DENY`, HSTS ve minimal bir CSP (`frame-ancestors 'none'` vb.).
- **Erişilebilirlik** — "İçeriğe geç" bağlantısı, ≥44 px dokunma hedefleri, iki temada AA metin kontrastı, mockup içeriği ekran okuyuculardan gizli ve tek etiketle tanımlı.

## Teknoloji

- [Next.js](https://nextjs.org) 16 (App Router, Cache Components / Partial Prerendering, Turbopack)
- React 19 · TypeScript
- Tailwind CSS 4 (token'lar `styles/tokens.css` içinde)
- next-intl · next-themes · lucide-react · qrcode
- ESLint (`eslint-config-next`)

## Lighthouse

Yerel üretim derlemesi, mobil profil, `/` sayfası:

| Performance | Accessibility | Best Practices | CLS |
|---|---|---|---|
| 99–100 | 100 | 100 | 0 |

## Yerelde çalıştırma

Gereksinim: Node.js ve npm.

```bash
npm ci
cp .env.example .env.local   # isteğe bağlı
npm run dev                  # http://localhost:3000
```

Üretim derlemesi:

```bash
npm run build
npm run start
```

### Ortam değişkeni

| Değişken | Açıklama |
|---|---|
| `NEXT_PUBLIC_SITE_URL` | Sitenin genel adresi (sonda `/` olmadan). `metadataBase` (canonical, hreflang, Open Graph), `sitemap.xml`, `robots.txt` ve derleme sırasında üretilen QR kodu için kullanılır. Boş bırakılırsa geçici bir yer tutucu adres kullanılır ve derleme uyarı verir. |

### Diğer komutlar

| Komut | Ne yapar |
|---|---|
| `npm run lint` | ESLint |
| `npm run qr` | QR kodunu (`public/qr/`) yeniden üretir |
| `npm run qr:verify` | Üretilen QR kodunu çözüp adresi doğrular |
| `npm run cv` | CV PDF'lerini yeniden üretir (yerel Chrome gerektirir) |

## Proje yapısı

```
app/              Next.js App Router (locale segmenti, sayfalar, OG görselleri, sitemap, robots)
components/
  shell/          Üst çubuk, tam ekran menü, dil/tema/paylaş düğmeleri, footer
  marketing/      Ana sayfa bölümleri (hero, öne çıkanlar, katalog, deneyim, hakkımda, iletişim)
  mockups/        Tarayıcı / telefon / TV / Mac pencere çerçeveleri ve "Temsilî arayüz" ekranları
  share/          QR kartı, paylaş penceresi, OG şablonu
  ui/             Buton, rozet, chip gibi temel bileşenler
config/           Marka ve gezinme ayarları
content/          Projeler, deneyim, beceriler ve site metinleri (tek içerik kaynağı)
messages/         Arayüz çevirileri (tr.json, en.json)
i18n/             next-intl yönlendirme ve istek ayarları
lib/              Yardımcılar (SEO, içerik, hareket)
styles/           Tasarım token'ları ve global stiller
cv/               CV şablonu ve verileri
scripts/          QR, ikon ve CV üretim betikleri
public/           Görseller, proje ekran görüntüleri, CV PDF'leri, QR
docs/             README ekran görüntüleri ve palet örnekleri
DESIGN.md         Kalıcı tasarım kuralları
```

---

## English

**Portfolio — Version 2 (Katalog).** A personal portfolio designed as the front door to a growing product ecosystem, presenting projects as a numbered catalogue.

> **Note:** This repository is an **alternative design (v2 "Katalog")**. The live site keeps using the **v1** design; this version is not deployed.

**Design direction.** Cool-grey paper with cobalt ink (`#eef0f3` / `#0b0c0e` / `#1f2de6` in light; `#0b0c0e` / `#eef0f3` / `#3355f5` fill and `#7aa2ff` links in dark). Type is Manrope plus JetBrains Mono, self-hosted via `next/font`. There is no app shell: one fixed, opaque 64 px top bar (sections in the middle from 1024 px; a full-screen menu below that). Home order: hero → featured → products and projects → what I do → experience → about, with contact closing every page. The single "moment" is the pinned featured section, which falls back to static rows on small screens, without JS, or with reduced motion.

**Features.** Turkish/English (`next-intl`, Turkish unprefixed, English under `/en`), light/dark themes that follow the OS (`next-themes`, `data-theme`), reduced-motion support, build-time QR code with a share dialog (copy link, PNG/SVG download), TR/EN PDF CV, dynamic Open Graph images per locale and project, sitemap/robots, and security headers (nosniff, referrer policy, permissions policy, frame denial, HSTS, minimal CSP).

**Stack.** Next.js 16 (App Router, Cache Components / PPR, Turbopack), React 19, TypeScript, Tailwind CSS 4, next-intl, next-themes, lucide-react, qrcode.

**Lighthouse** (local production build, mobile, `/`): Performance 99–100, Accessibility 100, Best Practices 100, CLS 0.

**Run locally.**

```bash
npm ci
cp .env.example .env.local   # optional; set NEXT_PUBLIC_SITE_URL
npm run dev                  # http://localhost:3000
```

`NEXT_PUBLIC_SITE_URL` is the public site URL (no trailing slash), used for metadata, sitemap, robots and the build-time QR code. If empty, a temporary placeholder is used and the build prints a warning.

Screenshots of every page live in [`docs/screenshots/`](docs/screenshots/); design rules in [`DESIGN.md`](DESIGN.md).
