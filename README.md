# THE GORILLA FACILITY

A browser-based WebXR gorilla facility game prototype.

## Run it
This is a static website. Publish the repository with GitHub Pages or connect it to a static-site host such as Render. No Node server or API key is needed for this prototype.

## Current prototype
- Custom gorilla avatar with no legs.
- Compact body scaling from headset height, aligned to the floor.
- Hand-tracked arms with a small fixed virtual downward reach adjustment.
- Maximum arm length to prevent stretched, rubber-like limbs.
- Exactly three digits per hand: index finger, middle finger, and thumb.
- Floor contact uses all three fingertips.
- Hard local-floor collision prevents hand pushes or gravity from moving the player below the floor.
- Gorilla Tag-style arm-powered movement: plant hands and push; no walk button.
- VR hand tracking and controller grip tracking.
- Dressing-room mirror and toggleable doctor coat, medical mask, and head strap.
- Startup simulation for short-player poses, fingertip contact, maximum arm reach, and floor safety.

## Notes
- Designed for a WebXR-capable VR browser, including Quest Browser.
- Built-in checks simulate positions and parse the JavaScript; real tracking and comfort still need testing on a headset.
- Passport inspection, hospital shifts, patients, story events, and anomaly systems are planned for later updates.
