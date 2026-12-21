# Bahay ni Kitt · Alpha Foxes Photobooth

Photobooth website for the **CSC-SOC Alpha Foxes year-end party** (Dec 21–22, 2026).
Takes 4 photos with a countdown and builds a "Bahay ni Kitt" TV-style strip: house logo with the eye, 4 CCTV-style shots (REC, CAM no., time), Alpha Foxes lower-third and a LIVE ticker.

## Using it at the party
1. Open the site on the booth laptop (Chrome, https) and allow the camera once.
2. The booth sits on a **welcome screen**. Guests tap anywhere (or press **Space**) to enter.
3. They fit everyone inside the **gold box** and press **START** (or **Space**). 4 shots with a countdown ring.
4. The strip slides out of the booth slot. **Download**, **Retake** (deletes that strip) or **Done**. It goes back to the welcome screen on its own after 60 s.
5. **Host controls**: the small HOST button (top right) or **H**. Countdown 3/5/10 s, front/back camera, mirror, sound, fullscreen, gallery.
6. End of the night: Host → Gallery → **Download all .ZIP**.

Shortcuts: Space (enter / start / done), H (host), G (gallery), F (fullscreen), Esc (back).

## Files
- `index.html` – everything (HTML/CSS/JS)
- `assets/badge.png` – SoC Student Council logo
- `assets/logo.png` – Bahay ni Kitt house logo
- `assets/fonts/` – Anton, VT323, Poppins (bundled so it works on weak Wi-Fi)
- `assets/js/jszip.min.js` – for the ZIP download

Strips never leave the device; nothing is uploaded.
