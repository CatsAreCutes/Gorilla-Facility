# THE GORILLA FACILITY

A browser-based WebXR gorilla facility game prototype.

## Run it
This is a static website. Publish the repository with GitHub Pages or connect it to a static-site host such as Render. No Node server or API key is needed for this prototype.

## Current prototype
- Gorilla character built from custom 3D geometry.
- First-person view offset slightly forward so the head does not cover the player's sight.
- No gorilla legs.
- Compact, proportional body scaling based on headset height, with the torso bottom aligned to the floor.
- Arms and hands follow tracked VR hand/controller positions.
- Downward virtual arm-reach adjustment so the index finger, middle finger, and thumb can plant on the floor.
- Arm-powered locomotion: plant your hands against the floor or walls and push to move. There is no walk button.
- VR hand tracking and controller grip tracking.
- Dressing-room mirror and toggleable doctor coat, medical mask, and head strap.
- Improved facility room, lockers, staff counter, lighting, and signs.
- Startup pose simulation for shorter player heights, floor contact, fingertip reach, and look-around body following.

## Notes
- Designed for a WebXR-capable VR browser, including Quest Browser.
- The built-in checks simulate positions and parse the JavaScript; real tracking and comfort still need testing on a headset.
- Passport inspection, hospital shifts, patients, story events, and anomaly systems are planned for later updates.
