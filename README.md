# Wolkite University Virtual Campus Tour (ወልቂጤ ዩኒቨርሲቲ)

An interactive, walkable 3D virtual tour of **Wolkite University's Main Campus (Gubrye)**, built with Three.js. Runs entirely in the modern web browser with zero installation required, featuring a complete bilingual (English and Amharic) interface.

---

## 🏛️ Highlights & Features

- **Iconic Main Entrance Gate (ዋና በር)**:
  - Procedurally modeled architectural replica matching the real Gubrye campus entrance.
  - Symmetrical cream concrete arch with porthole circular window cutouts over left and right pedestrian canopies.
  - Central stone-clad pillar topped with a crown disc, apex mast, and diagonal V-support trusses.
  - 4 suspended industrial bell lamps with night-time illumination.
  - Symmetrical pedestrian walk-through doors and white picket security vehicle gates.
  - Bold bilingual lettering: **WOLKITE UNIVERSITY** / **ወልቂጤ ዩኒቨርሲቲ**.
  - Perimeter boundary stone-base fencing with turquoise metal security railings.

- **Realistic Road Network & Fork**:
  - Main 9-meter campus entrance boulevard with black-and-white striped curbs.
  - Real-world **road fork** before the Central Library:
    - **Left Branch**: Leads straight to the Central Library entrance and loop drive.
    - **Right Branch**: Diagonal avenue leading to the Student Cafe and eastern campus.
  - Landscaped **central triangular median park** between the two roads, planted with tall cypress trees, willows, palm trees, and manicured golden hedges.

- **Key Campus Landmarks**:
  - **Central Library (ማዕከላዊ ቤተ-መጽሐፍት)**: Multi-story library building with surrounding driveway loop.
  - **Student Cafe (የተማሪዎች ካፌ)**: Large dining hall featuring a silver-gray hipped metal roof, attached kitchen wing, and an outdoor terrace with umbrella tables.
  - **Administration Complex (የአስተዳደር ቢሮ)**: Main administration offices.
  - **College of Engineering & Technology** and colleges.
  - **Campus Stadium (ስታዲየም)** and sports facilities.
  - **Outdoor Information Screen / LED Billboard**: Welcoming students beside the main entrance boulevard.

- **Bilingual Experience**:
  - Full support for both **English** and **Amharic (አማርኛ)** languages with authentic Ethiopic typography.
  - Toggle between English and Amharic anytime from the UI.

- **Interactive Navigation & Mini-Map**:
  - Guided waypoint tour flying smoothly from landmark to landmark.
  - Real-time 2D campus minimap showing player position, orientation, roads, and interactive location pins.
  - Day / Night lighting toggle with emissive building windows, glowing streetlamps, and arch lamps.

---

## 🎮 Controls

| Action | Desktop (Keyboard & Mouse) | Mobile / Touch |
| :--- | :--- | :--- |
| **Move** | `W`, `A`, `S`, `D` or Arrow Keys | On-screen virtual joystick (bottom-left) |
| **Run** | Hold `Shift` while moving | Double-tap & hold joystick |
| **Look Around** | Click and drag the mouse | Drag your finger across the screen |
| **Tap to Walk** | Click any point on the ground | Tap any spot on the ground |
| **Inspect Landmark** | Click any glowing pin or building | Tap on the pin or building |
| **Quick Info** | Press `E` when near a landmark | Tap the info icon |

---

## 🚀 Running Locally

No server setup or build step required! Simply clone the repository and open `index.html` in any modern web browser:

```bash
git clone https://github.com/Yosephjgb/Wolkite-University-Campus-Tour.git
cd Wolkite-University-Campus-Tour
# Double-click index.html or open with your favorite browser
```

---

## 🌐 Live Demo on GitHub Pages

You can enable GitHub Pages to view the 3D tour directly online:
1. Go to repository **Settings** -> **Pages**.
2. Under **Build and deployment**, select `Deploy from a branch`.
3. Choose branch `main` and folder `/ (root)`.
4. Click **Save** — your tour will be live at `https://yosephjgb.github.io/Wolkite-University-Campus-Tour/`!

---

## 🛠️ Built With

- **Three.js** (WebGL 3D Engine)
- **HTML5 Canvas** (Dynamic procedural textures & 2D minimap)
- **Vanilla JavaScript** (Zero external dependencies)
