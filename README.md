# GrabCal

A fare checker for TNVS (Grab) drivers in the Philippines.

- **My routes:** saved routes show the fair passenger fare range, from no surge up to the legal 2× max, for off-peak and rush hour. Tap a card to load it into the checker. A ⇄ button flips the direction.
- **Booking check:** enter the quoted fare, distance, time and pick-up distance to see the surge Grab applied and whether the fare is within the LTFRB fare matrix.
- **Profit:** what the driver keeps after commission and gas, per hour and per km.
- **Day log:** tracks bookings against the daily boundary and a take-home goal.
- **Fare matrix:** a collapsible box with the base fare, per km, per minute and pick-up fares for the selected vehicle.

Everything runs in the browser in one `index.html`. Routes, settings and the log are saved in that browser's local storage.

## Rates used

LTFRB TNVS fare matrix in effect since 28 Sep 2026:

| Vehicle | Base | Per km | Per min | Pick-up fare, 1–5 km |
|---|---|---|---|---|
| Hatchback | ₱55 | ₱13 | ₱2 | ₱24–₱120 |
| Sedan | ₱65 | ₱15 | ₱2 | ₱26–₱130 |
| AUV / SUV | ₱75 | ₱18 | ₱2 | ₱29–₱145 |
| Premium | ₱165 | ₱36 | ₱4 | ₱58–₱289 |

Surge is capped at 2× the distance and time charges. Pick-up fares follow LTFRB MC 2026-059 (no platform commission, none past 5 km). Check the rates against current LTFRB advisories before relying on them.

## Hosting

Hosted on GitHub Pages from the `main` branch root: Settings → Pages → Deploy from a branch → `main` / `(root)`. The site is at https://paulescobia13.github.io/GrabCal/ and every push to `main` redeploys. The repo has to stay public for Pages on a free account. (A `vercel.json` is included too, in case it moves to Vercel.)

## Install on your phone

GrabCal is a Progressive Web App. Open it in your phone's browser, then choose "Add to Home Screen" (Safari) or "Install app" (Chrome). After the first visit it works offline.
