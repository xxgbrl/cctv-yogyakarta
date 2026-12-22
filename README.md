# 📹 LIVE CCTV Yogyakarta

Platform sederhana untuk memantau kamera CCTV publik di seluruh wilayah **Daerah Istimewa Yogyakarta** secara real-time.

🌐 **Live site:**
- [cctv.zone.id](https://cctv.zone.id)
- [xxgbrl.github.io/cctv-yogyakarta](https://xxgbrl.github.io/cctv-yogyakarta)
- [cctvjogja.pages.dev](https://cctvjogja.pages.dev)
- [cctvjogja.netlify.app](https://cctvjogja.netlify.app)

---

## Wilayah yang Tersedia

| Wilayah | Server 1 | Server 2 |
|---|---|---|
| Kota Yogyakarta | ✅ cctv.jogjakota.go.id | ✅ cctv.jogjaprov.go.id |
| Kabupaten Bantul | ✅ bantulkab.go.id | ✅ cctv.jogjaprov.go.id |
| Kabupaten Sleman | ✅ 24jam.slemankab.go.id | ✅ cctv.jogjaprov.go.id |
| Kabupaten Kulon Progo | ❌ Belum tersedia | ✅ cctv.jogjaprov.go.id |
| Kabupaten Gunungkidul | ✅ app-smartcity.gunungkidulkab.go.id | ✅ cctv.jogjaprov.go.id |

---

## Struktur Folder

```
cctv-yogyakarta/
├── index.html
├── peta
│   ├── index.html
│   └── pin.png
├── jogjakota
├── jogjakota2
├── bantul
├── bantul2
├── sleman
├── sleman2
├── kulonprogo2
├── gunungkidul
├── gunungkidul2
├── youtube
├── about.html
├── contact.html
├── privacy-policy.html
├── terms-of-service.html
├── robots.txt
└── sitemap.xml
```

---

## Fitur

- 🎥 Streaming CCTV publik real-time via HLS (m3u8)
- 🔍 Pencarian kamera per wilayah
- 🗺️ Peta interaktif semua kamera, bisa difilter per grup
- 📍 Kamera tanpa lokasi dikelompokkan per daerah
- 🌧️ Radar hujan (data BMKG) di halaman peta
- 🔁 Daftar kamera gabungan dari API dan file statis
- 📱 Responsif — mobile & desktop friendly
- ⚡ Ringan, tanpa framework, pure HTML/CSS/JS
- 🌙 Dark mode by default

---

## Sumber Data

Seluruh stream CCTV berasal dari sumber **publik resmi**:

- [cctv.jogjakota.go.id](https://cctv.jogjakota.go.id)
- [cctv.jogjaprov.go.id](https://cctv.jogjaprov.go.id)
- [bantulkab.go.id](https://bantulkab.go.id/cctv)
- [24jam.slemankab.go.id](https://24jam.slemankab.go.id)
- [app-smartcity.gunungkidulkab.go.id](https://app-smartcity.gunungkidulkab.go.id/cctv)
- [binamarga.pu.go.id](https://binamarga.pu.go.id/cctv-non-tol)
- [cctv.badilag.net](https://cctv.badilag.net)
- [nusantara.kemenhub.go.id](https://nusantara.kemenhub.go.id/v2/layanan/cctv)
- [cctv.pt-yogyakarta.go.id](https://cctv.pt-yogyakarta.go.id/publik)

Data radar hujan bersumber dari [BMKG Stasiun Meteorologi Yogyakarta](https://stamet-yogya.bmkg.go.id).

Website ini **tidak menyimpan, merekam, atau memodifikasi** data video apapun. Seluruh stream tetap berada di server masing-masing instansi penyedia.

---

## Lisensi

Kode sumber website ini dilisensikan di bawah [MIT License](LICENSE).

Konten video CCTV adalah milik masing-masing instansi pemerintah penyedia dan tidak termasuk dalam lisensi ini.

---

*Platform ini dibuat untuk memudahkan masyarakat dalam memantau kondisi Daerah Istimewa Yogyakarta secara real-time.*
