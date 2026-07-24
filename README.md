

## 🔗 Explore the App

[**Click here to explore kinetic-typography**](https://zfryrgnci.github.io/kinetic-typography)

<div align="center">
  <img src="https://img.shields.io/badge/Status-Active-success.svg?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Tech-WebGL_|_GLSL-blue.svg?style=for-the-badge" alt="Tech" />
  <h1>🌪️ Generative Kinetic Typography Engine</h1>
  <p>A mathematical WebGL motion graphics engine that utilizes physics simulations, noise algorithms, and shaders to dynamically distort and animate 3D typography in the browser.</p>
</div>

## 🚀 Overview
The **Generative Kinetic Typography Engine** is a high-performance playground for code-driven graphic design. Instead of relying on manual keyframing in Adobe After Effects, this engine uses pure mathematics (WebGL & GLSL Shaders) to shatter, wave, and distort text in 3D space.

It converts font data into thousands of individual particles or vertices and applies physics algorithms (like fluid dynamics, gravity, and Perlin noise) to create organic, impossible typography animations perfect for title sequences or immersive web experiences.

## ⚙️ Key Features
- **Particle Text Generation**: Converts OpenType fonts into millions of responsive WebGL particles.
- **Shader-Driven Animation**: Uses custom vertex shaders to manipulate letters at 60 frames per second without CPU bottlenecking.
- **Interactive Physics**: Text reacts to mouse movement, creating ripples and repulsions dynamically.
- **High-Res Export**: Capture specific frames for use in poster design or graphic layout.

## 🛠️ Installation & Usage
This project uses pure Vanilla TypeScript and Vite for an unopinionated, blazing-fast WebGL pipeline.

1. Clone the repository:
   ```bash
   git clone https://github.com/zfryrgnci/kinetic-typography.git
   cd kinetic-typography
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Open `http://localhost:5173` in your browser.

## 🔮 Future Roadmap
- Implementation of audio-reactivity via the Web Audio API, making the text explode and pulse to the beat of a music track.

## ⚖️ License
MIT License - Free for personal and commercial use.
