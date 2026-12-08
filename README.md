# Saturday Robotics Lab

A full-screen schedule board for the Saturday robotics club, made for a classroom SMART Board.

## Schedule

| Time | Block |
|---|---|
| 10:00 – 12:00 | Build session 1 |
| 12:00 – 1:00 | Lunch |
| 1:00 – 3:00 | Build session 2 |

## Features

- Large seven-segment clock with fixed-width digits (nothing shifts as the time changes)
- Countdown and progress bar for the current block
- A robot that drives along a 10:00–3:00 track, with notches marking each reminder
- Bell at every block change, plus softer reminders during the long work blocks:
  - 11:00 halfway check-in
  - 11:50 ten minutes to lunch
  - 12:55 lunch ends in five minutes
  - 2:00 batteries on chargers
  - 2:45 cleanup
- PIN-protected settings (gear button, bottom-right corner). Default PIN: **1234**
  - Today's goals panel (on/off, one goal per line, `Team name: goal` bolds the team)
  - Edit block names, times and reminders
  - Sound on/off, volume, four built-in sounds, or upload your own audio files
  - Light/dark theme, full screen, change PIN
  - Preview any time of day to test bells and reminders

## Using it

Open `index.html` in a browser. To host it, turn on GitHub Pages:
**Settings → Pages → Build and deployment → Deploy from a branch → `main` / root → Save.**
The board will then be at `https://orlandoscience.github.io/robotics/`.

Notes:
- Browsers block sound until someone touches the page. Tap the yellow
  "Tap to turn on bell sounds" button once after the board loads.
- Settings and uploaded sounds are saved in the browser of the device you set
  them on, so set up the board on the SMART Board itself.
