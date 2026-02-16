Orrery — Interactive Solar System Explorer

An interactive, real-time visualization of the Solar System built using Three.js and jQuery.
This project simulates planetary motion and astronomical data in a dynamic 3D environment, allowing users to explore celestial bodies and their orbital characteristics intuitively.

🔗 Live Demo: http://alltheseworldsareyours.com

💻 Best experienced on desktop (mobile support is limited in the current version).

🚀 Overview

The Orrery provides a scalable model of the Solar System where users can:

Explore planets, asteroids, and other celestial bodies

View real-time orbital and physical data

Navigate through space using interactive controls

Access related Wikipedia resources

The visualization supports both an exaggerated educational view and a true-scale planetary system zoom, making it useful for learning as well as exploration.

✨ Key Features

🔭 Ephemerides for Solar System bodies (searchable for objects > 1 km radius)

🪐 Solar system–scale orrery with zoom to true planetary scale

📊 Live readouts of:

Physical characteristics

Orbital parameters

Right ascension / declination

Altitude / azimuth (based on user location)

Rise and set times

Apparent magnitude

⭐ Background star field (all stars above 7th magnitude)

🔗 Quick links to related Wikipedia articles and images

⚙️ URL parameters for location, time, and particle control

📦 Requirements

Three.js

jQuery

jQuery UI

Tween.js

🛠️ Setup
npm init
npm install three-js

🎮 Controls & Navigation
⌨️ Keyboard Controls

SPACE — Pause / Resume time

← / → — Adjust simulation speed

↓ — Jump to current time

↑ — Toggle chase mode

ESC — Release object focus

F2 — Toggle UI panels

F4 — Toggle celestial sphere

F8 — Toggle extra time info

🖱️ Mouse Controls

Click labels — Focus on object

Click info header/image — Open Wikipedia

Drag (L/M/R mouse) — Rotate / Zoom / Translate

Scroll wheel — Zoom to focus

🌍 HTTP Parameters

You can customize the view using URL parameters:

?x= Longitude (decimal degrees)

?y= Latitude (decimal degrees)

?t= Date (YYYYMMDDHHMM, supports years −9999 to 9999)

?n= Small asteroid limit

🧭 Potential Roadmap

📱 Mobile UI scaling

⚡ FPS-based object throttling

☄️ Support for hyperbolic comets (e.g., ‘Oumuamua)

🪨 Enhanced asteroid data and categorization

🌌 Planetarium sky shader

🛰️ Spacecraft / TLE support

🧮 NASA SPICE kernel integration

🎨 Procedural textures

🌠 Exoplanetary systems

⚖️ Lagrange points and Hill spheres

🥽 XR support

🚀 Hohmann transfer & delta-v solver

🌍 Gravitational simulations

⚡ Compute shader rewrite