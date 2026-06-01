<div align="center">

  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00C9FF,50:92FE9D,100:00C9FF&height=250&section=header&text=BMKG%20Gempa%20Web&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=40&desc=Realtime%20Earthquake%20Monitoring%20%7C%20Glassmorphism%20UI&descSize=18&descAlignY=65" alt="header" />

  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=00C9FF&center=true&vCenter=true&width=600&lines=Monitor+gempa+Indonesia+realtime;Glassmorphism+UI+with+bokeh+effects;Single+HTML+file+no+build+needed;Fully+responsive+mobile-first;Offline+fallback+data+support" alt="typing" />

  <br>

  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white&labelColor=1a1a2e" />
    <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white&labelColor=1a1a2e" />
    <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=white&labelColor=1a1a2e" />
    <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge&logo=opensourceinitiative&logoColor=white&labelColor=1a1a2e" />
  </p>

  <p>
    <img src="https://img.shields.io/github/stars/keika-sy/gempainfo_web?style=social" />
    <img src="https://img.shields.io/github/forks/keika-sy/gempainfo_web?style=social" />
  </p>

  <br>

  <a href="#-quick-start"><img src="https://img.shields.io/badge/⚡_Quick_Start-00C9FF?style=flat-square&color=00C9FF&labelColor=1a1a2e" /></a>
  <a href="#-features"><img src="https://img.shields.io/badge/✨_Features-92FE9D?style=flat-square&color=92FE9D&labelColor=1a1a2e" /></a>
  <a href="#-screenshots"><img src="https://img.shields.io/badge/📸_Screenshots-FFD93D?style=flat-square&color=FFD93D&labelColor=1a1a2e" /></a>
  <a href="#-deployment"><img src="https://img.shields.io/badge/🚀_Deployment-FF6B6B?style=flat-square&color=FF6B6B&labelColor=1a1a2e" /></a>

</div>

---

## 📖 Overview

**BMKG Gempa Web** adalah aplikasi web modern untuk memantau data gempa bumi di Indonesia secara realtime. Data diambil langsung dari API BMKG via siputzx.my.id dan ditampilkan dalam tampilan glassmorphism yang elegan — dark mode, bokeh background, dan fully responsive.

> **Single file.** Semua CSS, JavaScript, dan data fallback tertanam dalam satu file `index.html`. Tidak perlu build tools, npm install, atau framework. Buka file-nya langsung jalan.

```mermaid
graph LR
    A[Browser] -->|Fetch| B[api.siputzx.my.id]
    B -->|JSON| C[BMKG Data]
    C -->|Parse & Render| D[Glassmorphism UI]
    D -->|Auto Refresh| A
```

---

## ⚡ Quick Start

```bash
git clone https://github.com/keika-sy/gempainfo_web.git
cd gempainfo_web
open index.html        # macOS
# atau double-click file di Windows / Linux
```

> Tidak perlu server. File HTML standalone, tinggal buka di browser.

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 🎨 UI / UX
- **Glassmorphism** — Frosted glass cards dengan backdrop blur
- **Bokeh background** — Animated spotlight spots
- **Dark mode** — Deep navy palette dengan accent cyan
- **Noise texture** — Subtle grain overlay biar nggak flat
- **Minimal emoji** — Clean typography, bukan emoji spam

### 📱 Responsive
- **Mobile-first** — Single column, touch-friendly
- **Tablet** — 2-column grid
- **Desktop** — 3-column grid + full table
- **Mobile cards** — Table di mobile diubah jadi card layout

</td>
<td width="50%">

### 📡 Data Realtime
- **Gempa Terbaru** — Hero card dengan magnitudo besar & shakemap
- **15 Gempa Terkini** — M5.0+ dalam grid card dengan badge tsunami
- **Gempa Dirasakan** — M2.5+ dalam table/card dengan skala intensitas
- **Auto refresh** — Update otomatis tiap 5 menit
- **Live indicator** — Pill status dengan animasi pulse

### 💾 Fallback
- **Embedded dataset** — Kalau API gagal / CORS, pakai data fallback
- **Graceful error** — Tombol retry, nggak blank putih
- **Offline-ready** — Bisa dibuka tanpa internet (data statis)

</td>
</tr>
</table>

---

## 🏗️ Structure

```
📁 gempainfo_web/
│
├── 📄 index.html      ← 1 file berisi semua
│   ├── 🎨 CSS (embedded)    ← Glassmorphism + responsive breakpoints
│   ├── ⚡ JS (embedded)      ← Fetch API + render engine + fallback
│   └── 📊 Data (embedded)     ← Fallback JSON dataset
│
└── 📄 README.md             ← Dokumentasi ini
```

### Render Engine

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as API
    participant F as Fallback
    participant R as Render

    B->>A: fetch(api.siputzx.my.id)
    alt API OK
        A-->>B: JSON gempa
    else API Fail / CORS
        B->>F: use embedded data
    end
    B->>R: renderAuto()
    B->>R: renderTerkini()
    B->>R: renderDirasakan()
    B->>R: renderDirasakanMobile()
    R-->>B: DOM updated
    Note over B: setInterval 5min
```

---

## 📸 Screenshots

<div align="center">

| Desktop Hero | Desktop Grid | Mobile View |
|:----------:|:------------:|:-----------:|
| <img src="https://via.placeholder.com/280x400/0d1117/00C9FF?text=Desktop+Hero" width="280" /> | <img src="https://via.placeholder.com/280x400/0d1117/92FE9D?text=Card+Grid" width="280" /> | <img src="https://via.placeholder.com/280x400/0d1117/FFD93D?text=Mobile+View" width="280" /> |

| Mobile Cards | Dark Table | Bokeh BG |
|:------------:|:----------:|:--------:|
| <img src="https://via.placeholder.com/280x400/0d1117/25D366?text=Mobile+Cards" width="280" /> | <img src="https://via.placeholder.com/280x400/0d1117/FF6B6B?text=Data+Table" width="280" /> | <img src="https://via.placeholder.com/280x400/0d1117/9B59B6?text=Bokeh+Effect" width="280" /> |

</div>

> 💡 Ganti placeholder images dengan screenshot asli dari web app. Upload ke folder `docs/screenshots/`.

---

## 🔧 Customization

### Warna

Edit CSS variables di bagian `<style>`:

```css
:root {
  --accent: #00d4ff;        /* Cyan highlight */
  --danger: #ff6b6b;        /* Red alert */
  --success: #6bcb77;       /* Green status */
  --bg: #0d1117;            /* Dark background */
}
```

### Interval Refresh

```javascript
setInterval(loadData, 300000); // default 5 menit
```

---

## 🚀 Deployment

### GitHub Pages

1. Push repo ke GitHub
2. **Settings → Pages** → Deploy from branch `main`
3. Live di `https://keika-sy.github.io/gempainfo_web/index.html`

### Netlify Drop

1. Buka [netlify.com/drop](https://app.netlify.com/drop)
2. Drag & drop file `index.html`
3. Dapat URL instant

### Vercel

```bash
npm i -g vercel
vercel --prod
```

### Static Hosting (cPanel / FTP)

Upload `index.html` ke `public_html`. Tidak perlu server-side processing.

---

## 🛠️ Tech Stack

<div align="center">

| Tech | Purpose | Badge |
|:----:|:-------:|:-----:|
| **HTML5** | Markup | ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) |
| **CSS3** | Styling | ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) |
| **JavaScript ES6+** | Logic | ![JS](https://img.shields.io/badge/JS-ES6+-F7DF1E?logo=javascript&logoColor=black) |
| **BMKG API** | Data | ![BMKG](https://img.shields.io/badge/BMKG-Data-00C9FF) |
| **Inter Font** | Typography | ![Inter](https://img.shields.io/badge/Inter-Google%20Fonts-4285F4) |

</div>

---

## 📈 Star History

<div align="center">

[![Star History Chart](https://api.star-history.com/svg?repos=keika-sy/gempainfo_web&type=Date)](https://star-history.com/#keika-sy/gempainfo_web&Date)

</div>

---

## 🤝 Contributing

```bash
git checkout -b feature/amazing-feature
git commit -m "feat: add amazing feature"
git push origin feature/amazing-feature
# Open Pull Request
```

---

## 📜 License

MIT License — lihat file [`LICENSE`](LICENSE).

---

## 🙏 Credits

- [BMKG](https://bmkg.go.id) — Badan Meteorologi, Klimatologi, dan Geofisika
- [siputzx.my.id](https://api.siputzx.my.id) — BMKG API wrapper
- [Capsule Render](https://github.com/kyechan99/capsule-render) — Header animation
- [Readme Typing SVG](https://github.com/DenverCoder1/readme-typing-svg) — Animated text
- [Inter Font](https://fonts.google.com/specimen/Inter) — Typography

---

<div align="center">

  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00C9FF,50:92FE9D,100:00C9FF&height=120&section=footer" alt="footer" />

  <br>

  **Stay safe and informed.**

  <a href="https://github.com/keika-sy/gempainfo_web">⭐ Star</a> •
  <a href="https://github.com/keika-sy/gempainfo_web/issues">🐛 Bug</a> •
  <a href="https://github.com/keika-sy/gempainfo_web/discussions">💬 Diskusi</a>

</div>
