# ⚛️ Dashboard PLTN — Analisis Percakapan Media Sosial Indonesia

Dashboard interaktif analisis sentimen, topik, dan tren percakapan media sosial seputar **Pembangkit Listrik Tenaga Nuklir (PLTN)** Indonesia.

## 📊 Fitur Dashboard

| #   | Visualisasi               | Jenis Chart                   |
| --- | ------------------------- | ----------------------------- |
| 1   | KPI Summary               | KPI Cards                     |
| 2   | Distribusi Platform       | Bar Chart                     |
| 3   | Komposisi Engagement      | Stacked Bar                   |
| 4   | Distribusi Sentimen       | Donut Chart                   |
| 5   | Sentimen per Platform     | 100% Stacked Bar              |
| 6   | Distribusi Topik          | Horizontal Bar + Line overlay |
| 7   | Heatmap Topik × Sentimen  | HTML Heatmap Table            |
| 8   | Volume Percakapan Bulanan | Bar + Line (dual axis)        |
| 9   | Evolusi Topik per Bulan   | Stacked Area Chart            |
| 10  | Top 10 Konten             | Custom Horizontal Bar List    |

---

## 🗂️ Data

- **Periode:** Januari – November 2026
- **Total konten:** 2.632
- **Platform:** YouTube, Instagram, Twitter, TikTok, Facebook, Threads
- **Total reach:** 76,4 Juta
- **Total engagement:** 3,0 Juta

---

---

## 🛠️ Tech Stack

- **Chart.js 4.4** — semua visualisasi interaktif
- **Vanilla HTML/CSS/JS** — zero framework, zero build step
- **Data embedded** — satu file `index.html`, tidak butuh server

---

## 📁 Struktur File

```
pltn-dashboard/
├── index.html          ← Dashboard utama (single file, siap publish)
└── README.md
```
