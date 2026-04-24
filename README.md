---
title: OpenLabs v2.0
emoji: 🧪
colorFrom: indigo
colorTo: blue
sdk: static
pinned: false
---

# OpenLabs v2.0 🧪

Welcome to **OpenLabs v2.0**, a free, open-source 3D VR research platform. This project aims to bring the power of high-fidelity physics simulations to every human, starting with an interactive chemistry lab.

## 🌟 Vision

Our mission is to democratize scientific research by providing a zero-gatekeeping, browser-native platform for hands-on learning in chemistry, biology, physics, and skilled trades.

> "The only asset you truly own is your mind."

---

## 🚀 Live Demo (Hugging Face Space)

You can interact with the latest version of OpenLabs directly below:

<iframe
	src="https://truegleai-openlabs-v2-0.static.hf.space"
	frameborder="0"
	width="100%"
	height="600px"
></iframe>

---

## 📖 Quickstart Guide

To get your own instance of OpenLabs v2.0 running locally, follow these steps:

### 1. Clone the Repository
```bash
git clone https://github.com/truegleai/OpenLabs_v2.0.git
cd OpenLabs_v2.0
```

### 2. Run Locally
Since this is a static web application, you can simply open `index.html` in any modern web browser:
```bash
open index.html
```

### 3. Controls
- **Rotate Camera**: Left-click and drag.
- **Zoom**: Scroll wheel or pinch.
- **Move Beakers**: Left-click on a beaker and drag it.
- **Trigger Reaction**: Tilt a beaker (automatically happens when dragging near another beaker) to pour.

---

## 🛠 Project Structure
- `index.html`: The core application containing Three.js and Ammo.js physics logic.
- `README.md`: Project overview and mission.
- `Quickstart.md`: Detailed setup instructions.

---

## 🛡 Security & Hardening
- **Sanitized Logic**: All physics calculations are performed locally in the client's browser.
- **Dependency Integrity**: Uses pinned versions of Three.js and Ammo.js via trusted CDNs.
- **Privacy First**: No user data is collected or transmitted; all experiments stay on your machine.

---

Built with ❤️ by the Open Research Community.
