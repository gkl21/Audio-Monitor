# Sound Meter

Mobile web app for live sound monitoring: an SPL meter (A/C/Z, Fast/Slow, Leq, Max, target and limit) and a real-time frequency graph with feedback detection and a heat map.

## Host on GitHub Pages
1. Create a new repo and upload `index.html`, `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`.
2. Settings > Pages > Deploy from branch > `main` / root.
3. Open the Pages URL on the phone. Add to Home Screen to run it full screen.

It must be served over https for microphone access. Opening the file directly will not work.

## Calibrate
Settings > Calibration. Phone next to a reference SPL meter, same weighting, steady pink noise. Type the meter reading and tap Calibrate.
