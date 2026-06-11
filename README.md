# 3D City Aerial View

A 3D city aerial view scene built entirely with Three.js primitives.

## Features

- **City grid** with roads, sidewalks, and center line markings
- **Procedurally generated buildings** of varying heights with illuminated windows
- **Parks** with cone-shaped trees and walking paths
- **Street lamps** with glowing spheres and point lights
- **Vehicles** (simple boxes) scattered on roads
- **River** with banks and a bridge
- **Helicopter** orbiting the city with spinning rotor and blinking light
- **Central skyscraper** with glass material and antenna
- **Clouds** made of box primitives
- **Night-time atmosphere** with fog, moonlight, and warm lighting
- **Orbit controls** — drag to rotate, scroll to zoom, right-drag to pan

## Tech

- Three.js (loaded via CDN importmap)
- Only primitive geometries: Box, Cylinder, Cone, Sphere, Plane
- OrbitControls for camera interaction
- PCF shadow mapping, ACES filmic tone mapping
- Pure client-side — no build step required

## Run

Just open `index.html` in a browser, or serve with any static server:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`

## View Live

https://ajuroshan.github.io/3d-city-aerial/
