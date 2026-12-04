# Sakhivas Medical – Vascular Imaging App (PWA)

An installable, offline-capable web app. All imaging runs on the device, and nothing is uploaded.

## Run locally
    cd sakhivas-app && python3 -m http.server 8080
Open http://localhost:8080. The camera needs **https** or **localhost**.
To skip the camera, add `?source=demo` to the address.

## Put it on your phone
Host the folder on any HTTPS static host (Netlify, Vercel, GitHub Pages, or your own
www.sakhivasmedical.com). Then open it on the phone and choose "Add to Home Screen" / "Install app".

## Files
- index.html: the whole app (UI + imaging engine)
- sw.js: offline cache · manifest.webmanifest + icon.svg: install metadata

## Features
- Live Scan: camera, demo arm or photo. Real-time vein overlay, Scan Quality (Good/Fair/Poor),
  Confidence %, vessel size, target-site guide, coaching hints, Live/Enhanced/Map-only views,
  freeze, light toggle, front/rear camera, sensitivity slider.
- Vascular Map: review a captured scan, overlay opacity, before/after slider, numbered markers,
  reference ID / site / notes, export PNG, share, delete.
- History: search, stats, open past scans.
- Settings: visible vs NIR-attachment mode, detection region, processing quality, overlay colour/glow,
  PIN lock (PBKDF2), auto-lock, auto-delete after N days, delete all, reset.
- Safety: professional-use disclaimer that must be accepted before first use.

## Puncture guidance (where to insert, what to avoid)
- Up to 3 ranked sites: white ring 1 = suggested, teal 2–3 = alternatives. Sites are scored on how straight,
  wide and well-defined the vein is, and on distance from forks, dark areas and the frame edge.
- Needle-direction arrow toward the heart: tap "Hand side" on the live view to say where the patient's hand is.
- Amber diamonds = vein forks (avoid, valves are common there). Amber dashed circle = dark area (possible bruise/haematoma,
  scar, tattoo or mole; avoid).
- "Needs attention" list: no suitable vein, narrow or faint veins, curving vein, dark areas, forks, low confidence,
  and a standing reminder to palpate for arterial pulse.
- No site is suggested when detection confidence is low.
- "Before you puncture" checklist (saved per scan).

## Important
This is a visualization prototype, not a cleared medical device. With a normal phone camera,
how well veins show up depends on skin tone, lighting and vessel depth. True sub-surface imaging
needs the NIR hardware (850 nm LEDs + IR-pass camera). Choose "NIR attachment" mode in Settings when it is connected.
Clinical use requires validation and regulatory clearance (e.g. FDA 510(k) / CE MDR).
