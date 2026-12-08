# Robotics Lab

A full-screen schedule board for robotics lab time, made for a classroom SMART Board.

Live board: https://orlandoscience.github.io/robotics/

## Schedules

The board picks the schedule by day of the week and switches automatically at midnight.

**Weekday schedule** (Sunday–Friday by default)

| Time | Block |
|---|---|
| 3:30 – 6:00 | Lab session |

Reminders: 4:45 halfway check-in, 5:30 batteries on chargers, 5:45 cleanup.

**Saturday schedule**

| Time | Block |
|---|---|
| 10:00 – 12:00 | Build session 1 |
| 12:00 – 1:00 | Lunch |
| 1:00 – 3:00 | Build session 2 |

Reminders: 11:00 halfway check-in, 11:50 ten minutes to lunch, 12:55 lunch ends in five minutes,
2:00 batteries on chargers, 2:45 cleanup.

## Features

- Large seven-segment clock with fixed-width digits (nothing shifts as the time changes)
- Countdown and progress bar for the current block
- A robot that drives along the day's track, with hour marks and notches for each reminder
- Bell at every block change, plus softer reminders with an on-screen banner
- PIN-protected settings (gear button, bottom-right corner). Default PIN: **1234**
  - Choose which schedule runs each day, or set a day to "No lab"
  - Edit each schedule: add, remove or retime blocks (work or break) and reminders
  - Today's goals panel (on/off, one goal per line, `Team name: goal` bolds the team)
  - Sound on/off, volume, four built-in sounds, or upload your own audio files
  - Light/dark theme, full screen, change PIN
  - Preview any day and time to test bells and reminders

## Notes

- Browsers block sound until someone touches the page. Tap the yellow
  "Tap to turn on bell sounds" button once after the board loads.
- Settings and uploaded sounds are saved in the browser of the device you set
  them on, so set up the board on the SMART Board itself.
- Anything pushed to `main` is published to the live board within a minute or two.
