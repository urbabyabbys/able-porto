# A-BLE OS 2000 — Interactive DKV Portfolio Workstation

> **A retro Windows 2000 & Swiss brutalist interactive portfolio workstation.**  
> Crafted by **Cheishar Abdil Adzani (Able)** using vanilla HTML5, CSS3, JavaScript, and the Web Audio API.

---

## 🌐 Live Demo on GitHub Pages
Once deployed to GitHub Pages, access the portfolio workstation at:
```
https://<your-username>.github.io/<repository-name>/
```

---

## 🖥️ System Features
- **Authentic Windows 2000 / Y2K UI**: Pixel-accurate 3D bevels, classic titlebars, Draggable windows, taskbar with active process tabs, and start menu.
- **Mochi Desktop Pet**: Dynamic animated desktop companion with walking cycles, grooming routines, interactive chat assistant, and Web Audio meow sounds.
- **Anti-Virus Retro Mini-Game**: Interactive boot sequence and nostalgic system defense challenge.
- **Audio Synthesizer Engine**: 100% procedural Web Audio API sound effects (no external audio files needed).
- **Interactive Project Showcase**:
  - `BRANDING`: 3 Brand Identity systems & guidelines (`NOIR_BRAND_SYSTEM.ai`, `BRAND_SYSTEM_02.ai`, `BRAND_SYSTEM_03.ai`).
  - `POSTER_ART`: Y2K Swiss dither exhibition poster (`POSTER_EXHIBIT_Y2K.psd`).
  - `DRAWING`: Underground zine risograph editorial (`ZINE_EDITORIAL_VOL1.indd`).
  - `VIDEOGRAPHY`: Synthesizer UI design system, motion capture timeline, cinematic storyboard, and analog CRT glitch video (`RETRO_UI_DESIGN_SYSTEM.fig`, `MOTION_CAPTURE_02.avi`, `CINEMATIC_REEL_03.avi`, `EXPERIMENTAL_VIDEO_04.avi`).
- **Mobile Responsive**: Built-in landscape orientation lock with retro boot warning and optimized layouts.

---

## 📁 Clean Repository Structure
```
├── index.html                       # Primary entry point (served by GitHub Pages)
├── windows_2000_dkv_portfolio.html  # Standalone portfolio workstation
├── assets/
│   └── image/                       # Optimized web graphics & sprites (~8.4 MB)
├── .gitignore                       # Clean Git exclusion rules (ignores raw files & OS cache)
└── README.md                        # Documentation & setup guide
```

---

## 🚀 How to Deploy on GitHub Pages (Step-by-Step)

### Cara 1: Upload Langsung via Web GitHub (Paling Mudah)
1. Buka [github.com](https://github.com/) dan login ke akun GitHub kamu.
2. Klik tombol **New** (ikon hijau) untuk membuat repository baru:
   - Beri nama repository, misalnya: `portfolio-able` atau `portfolio-windows2000`.
   - Pilih **Public**.
   - Jangan centang "Add a README file" (karena kita sudah punya README).
   - Klik **Create repository**.
3. Di halaman repository baru, klik link **"uploading an existing file"**.
4. Drag & drop file/folder berikut ke dalam kotak upload browser:
   - `index.html`
   - `windows_2000_dkv_portfolio.html`
   - `README.md`
   - Folder `assets/`
5. Beri commit message (misalnya `Initial release of A-BLE OS 2000`) lalu klik **Commit changes**.
6. Masuk ke tab **Settings** di repo GitHub > klik menu **Pages** di sidebar kiri.
7. Pada bagian **Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: pilih **main** (atau **master**), folder: **/ (root)**
   - Klik tombol **Save**.
8. Tunggu sekitar 1–2 menit, refresh halaman Pages, dan link website portofolio kamu sudah aktif online! 🎉

---

### Cara 2: Menggunakan Git CLI
```bash
git init
git add .
git commit -m "feat: A-BLE OS 2000 Portfolio with Mochi Desktop Pet"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo-name>.git
git push -u origin main
```
*Setelah push, aktifkan GitHub Pages melalui menu **Settings > Pages**.*
