# Bahay ni Kitt · Alpha Foxes Photobooth

Photobooth website for the **CSC-SOC Alpha Foxes year-end party** (Dec 21–22, 2026).
Takes 4 photos with a countdown and builds a "Bahay ni Kitt" TV-style strip: house logo with the eye, 4 CCTV-style shots (REC, CAM no., time), Alpha Foxes lower-third and a LIVE ticker.

## Using it at the party
1. Open the site on a laptop with a webcam (or a phone/tablet). It must be **https** (GitHub Pages is fine) or the camera won't turn on.
2. Click **Turn on camera** and allow camera access.
3. Press **START** (or the **Space** bar). 4 shots, one strip.
4. Download / Share / Print the strip. It returns to the camera after 90 s.
5. Every strip is kept in the **Gallery** on that device. At the end of the night, open Gallery → **Download all (ZIP)**.

Options: 3/5/10 s timer, switch camera (front/back), mirror on/off, sound on/off, fullscreen.

## Files
- `index.html` – everything (HTML/CSS/JS)
- `assets/badge.png` – SoC Student Council logo
- `assets/logo.png` – Bahay ni Kitt house logo
- `assets/fonts/` – Anton, VT323, Poppins (bundled so it works on weak Wi-Fi)
- `assets/js/jszip.min.js` – for the ZIP download

Strips never leave the device; nothing is uploaded.
