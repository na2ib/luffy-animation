# Luffy Transformation - Cinematic Gear 4

A highly dynamic, cinematic web animation of Monkey D. Luffy's Gear 4 transformation, crafted entirely using **Pure HTML and CSS**. No JavaScript is used in this project.

## 🚀 Overview

This project refactors a static CSS sprite sheet into a professional, high-impact anime scene. By using advanced CSS techniques such as layered `div`s, pseudo-elements, and highly synchronized `@keyframes`, the scene creates an illusion of intense speed, weight, and atmospheric depth.

## ✨ Key Features (Pure CSS)

* **Impact VFX & Lightning**: Utilizing `filter: drop-shadow(...)` and dynamically animated scale properties to create glowing rings and Conqueror's Haki sparks that flash perfectly in sync with the punches.
* **Camera Shake & Recoil**: Global screen-shake is applied to the viewport, while Luffy's body undergoes a precise recoil translation using `transform: translate3d` to simulate sheer physical force.
* **Multi-Fist Motion Blur**: Using layered elements with slightly offset, negative `animation-delay` and `filter: blur()`, creating a Gatling-gun after-image trail.
* **Atmospheric Depth**: A dynamic pulsing vignette provides framing, and falling Sakura petals animated via varying duration arrays add a foreground parallax layer (fitting the Wano theme).
* **Hardware Accelerated**: The codebase extensively relies on `transform`, `opacity`, and `will-change` properties to ensure smooth 60fps rendering without blocking the main thread.
* **CSS Custom Properties**: Controlled pacing, sizing, and colors via `:root` variables, making tweaking effects effortless.

## 📁 File Structure

```text
/
├── index.html       # Structural layout and effect layering (Steam, Petals, Sparks).
├── style.css        # Core styling, variables, and all @keyframes animation logic.
├── wano.avif        # High-resolution Wano-themed background image.
└── gear4x.png       # Original Sprite-sheet representing Luffy's punch frames.
```

## 🛠️ How to Customize

All core timing and aesthetics are managed via CSS Custom Properties. Simply edit the `:root` pseudo-class at the top of `style.css`:

```css
:root {
  --anim-duration: 1s;            /* Core pacing. Lower it (e.g. 0.7s) for a faster, more intense barrage. */
  --haki-red: #ff1a1a;            /* Primary color of lightning and punch glows */
  --haki-dark: #220000;           /* Secondary dark gradient color for Haki sparks */
  --impact-glow: rgba(255, 40, 40, 0.9); /* Inner brightness for the blast rings */
  --sakura-color: #ffb7c5;        /* Color of the falling petals */
}
```

## 🏃 Running the Project

Because the project relies entirely on static files (HTML, CSS, images), it doesn't strictly require a server, though it uses one in this environment for robust previewing.

**To Preview locally:**
1. Clone or download the files.
2. Ensure you have Node.js installed.
3. Run `npm install` and then `npm run dev` to start the local Express server on port 3000.
4. Navigate to `http://localhost:3000` in your web browser.
