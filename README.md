# Five Nights at Freddy's 3 - WebGL Interactive Experience

An immersive 3D survival horror simulation built with **Three.js**, featuring a custom raycasting physics engine, dynamic dual-layer collision detection, and a scripted cinematic state machine.

## 🚀 Key Technical Features

### 1. Custom Physics & Collision Engine

Unlike standard camera controls, this project implements a custom physics system built from scratch:

* **Raycasting Locomotion:** Uses 3-point horizontal raycasting (shoulder-width) for wall detection and vertical raycasting for ground/ceiling snapping (gravity simulation).
* **Dual-Layer Enemy Interaction:**
  * *Physical Hitbox:* Invisible barriers generated from the model's skeleton (`Object_8`) to prevent player clipping.
  * *Kill Zone Logic:* Proximity-based sphere triggers that initiate game-over sequences upon contact.

### 2. Cinematic State Machine

A hybrid system managing seamless transitions between game states:

* **Free Roam:** First-person exploration with flashlight mechanics.
* **Cinematic Mode:** A scripted sequencer handling camera interpolations (Dolly Zoom, Orbit, Curved Paths) and event triggers.
* **CCTV Simulation:** Logic to simulate security camera feeds with distinct focal lengths and rotations.

### 3. Graphics & Atmosphere

* **Post-Processing Pipeline:** Utilizes `EffectComposer` for reactive **Glitch Effects**, **Bloom** (for animatronic eyes), and CRT Scanlines.
* **Dynamic Lighting:** Procedural flickering logic for arcade screens and volumetric-style spot lighting.
* **Skeletal Animation:** Integrated `AnimationMixer` for handling Springtrap's idle and walking cycles synchronized with movement vectors.

## 🛠️ Tech Stack

* **Core:** JavaScript (ES6+), WebGL
* **Library:** [Three.js](https://threejs.org/)
* **Tooling:** Vite (Build Tool)
* **Assets:** GLTF/GLB Models, 3D Spatial Audio

## 🎮 Controls

* **W / A / S / D** : Move Character
* **Mouse** : Look Around
* **F** : Toggle Flashlight
* **Tab** : Toggle Debug Mode (Visualize Hitboxes & Raycasters)
* **1** : Start Shift (Free Roam Mode)
* **2** : View Cameras (Cinematic Mode)

## 📦 How to Run

To run this project locally, ensure you have [Node.js](https://nodejs.org/) installed.

1. **Clone the repository**

    ```bash
    git clone [https://github.com/USERNAME-ANDA/fnaf3-webgl.git](https://github.com/USERNAME-ANDA/fnaf3-webgl.git)
    cd fnaf3-webgl
    ```

2. **Install dependencies**

    ```bash
    npm install
    ```

3. **Run Development Server**

    ```bash
    npm run dev
    ```

    Open the local server link (e.g., `http://localhost:5173`) in your browser.

---

# 1. Inisialisasi Git di folder ini

git init

# 2. Masukkan semua file ke antrian upload

git add .

# 3. Simpan perubahan (Commit)

git commit -m "Initial commit: Complete FNAF 3 engine with physics and collision system"

# 4. Ubah nama branch utama jadi 'main' (standar internasional)

git branch -M main

# 5. Hubungkan folder lokal ke GitHub (Ganti URL dengan URL repo Anda sendiri)

git remote add origin <https://github.com/USERNAME_GITHUB_ANDA/fnaf3-webgl-experience.git>

# 6. Upload kode

git push -u origin main
