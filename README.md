# 🖼️ MRX Slider — Split-Column GSAP Image Scroller

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP_3-88CE02?style=for-the-badge&logo=greensock&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=github&logoColor=white)

A full-viewport, multi-column **Split-Screen Image Slider** built with **Vanilla JavaScript**, **CSS3**, **HTML5**, and **GSAP 3**[cite: 22, 23, 24]. Slices high-resolution landscape photography across three vertical columns that alternate sliding up and down with `Power4.easeInOut` easing, paired with a dual-ring custom lerped cursor and multi-input navigation[cite: 22, 23].

🔗 **Live Demo:** [the12x.github.io/scroller](https://the12x.github.io/scroller/)[cite: 25]

---

## ✨ Features

- **Alternating 3-Column Split Transitions:**
  - Dynamically slices full-bleed background images into 3 vertical viewport columns (`cols = 3`) aligned via CSS custom property offsets (`--x`).
  - Animates alternating columns in opposite vertical directions (`up` and `down`) using **GSAP 3** (`Power4.easeInOut`, `2.3s` duration) while preloading images to prevent flicker.
- **Custom Dual-Ring Lerped Cursor:**
  - Replaces the native desktop cursor with a crisp inner dot (`.cursor`) and a smooth linear-interpolated outer SVG ring (`.cursor-f`) using `mix-blend-mode: difference` and click-scale feedback (automatically hidden on touch devices).
- **Multi-Modal Navigation Controls:**
  - **Keyboard:** Navigate slides with `ArrowUp`, `ArrowDown`, `ArrowLeft`, or `ArrowRight`.
  - **Mouse & Touch:** Supports mouse wheel scrolling, click-and-drag gestures, touch swipe gestures, and dedicated on-screen directional arrow buttons.
- **Zero-Build Static Architecture:**
  - Cleanly separated into `index.html`, `style.css`, and `script.js` with Google Fonts **Sen** typography and GSAP 3 via CDN[cite: 22, 23, 24, 25].

---

## 📊 Languages Used

![Top Language](https://img.shields.io/github/languages/top/THE12X/scroller?style=for-the-badge&color=F7DF1E)
![Language Count](https://img.shields.io/github/languages/count/THE12X/scroller?style=for-the-badge&color=1572B6)

| Language | Icon | Share | Usage |
| :--- | :--- | :---: | :--- |
| **JavaScript** | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) | `53.7%` | 3-column DOM slicing, GSAP alternating slide timelines, `lerp` cursor loop & wheel/touch/key handlers |
| **CSS** | ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) | `36.1%` | Full-viewport flex columns, `--x` image slice alignment, `mix-blend-mode` cursor & button styling |
| **HTML** | ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) | `10.2%` | Main slider stage (`#main`), title overlay, keyboard hint bar, navigation controls & GSAP CDN script[cite: 22, 23, 24, 25] |

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend Core** | HTML5, CSS3 (Flexbox, CSS Custom Properties, `mix-blend-mode`), Vanilla JavaScript (ES6+, `requestAnimationFrame`) |
| **Animation & Typography** | GSAP 3 (`gsap.min.js`), Google Fonts (`Sen`) |
| **Deployment** | GitHub Pages[cite: 22, 23, 24, 25] |

---

## 📂 Project Structure

```text
scroller/
├── index.html             # Slider stage (#main), title overlay, navigation buttons & GSAP CDN import
├── style.css              # Split-column layout, custom SVG cursor styles & blend-mode typography
├── script.js              # Column generator, alternating GSAP slide transitions, cursor lerp & input events
├── icon.ico               # Website favicon
└── README.md              # Project documentation[cite: 22, 23, 24, 25]
```

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/THE12X/scroller.git](https://github.com/THE12X/scroller.git)
   cd scroller
   ```
2. **Run locally:**
   Open `index.html` directly in any modern browser or serve it locally:
   ```bash
   npx serve .
   ```

---

## 👤 Author

**Mohamed Kammou (MRX)**
- GitHub: [@THE12X](https://github.com/THE12X)
- LinkedIn: [mohamedkammou](https://www.linkedin.com/in/mohamedkammou)
- Email: mrxmk700@gmail.com
