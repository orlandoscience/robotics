# Robotics Lab

A full-screen schedule board for robotics lab time, made for a classroom SMART Board.

Live board: https://orlandoscience.github.io/robotics/

## Schedules

The board picks the schedule by day of the week and switches automatically at midnight.

**Weekday schedule** (Sunday–Friday by default)

| Time | Block |
|---|---|
| 3:30 – 6:00 | Lab session (students start arriving at 3:30) |

Reminders: 4:00 Club start, 5:00 Check-in, 5:45 Cleanup.

**Saturday schedule**

| Time | Block |
|---|---|
| 10:00 – 12:00 | Build session 1 |
| 12:00 – 1:00 | Lunch |
| 1:00 – 3:00 | Build session 2 |

Reminders: 11:00 Check-in, 11:50 Lunch prep, 12:55 Back from lunch, 2:00 Batteries, 2:45 Cleanup.

## What the board shows

- A large countdown to the end of the lab day (or to the start, before lab), with the day's start and end times
- The current time with seconds in the top right, next to the status chip
- Today's plan, with a progress bar and time left for each block
- A robot that drives along the whole day's track. Tap the robot to see what's next, like "14:58 until Club start"
- Hover or tap a yellow triangle to see that reminder
- A bell at every block change, and a softer chime with an on-screen banner for each reminder

## Settings

Tap the gear button (bottom-right corner) twice within 0.4 seconds. Default PIN: **1234**.

- Which schedule runs each day, or "No lab"
- Edit each schedule: add, remove or retime blocks (work or break) and reminders (time, short label, banner text)
- Today's goals panel (one goal per line, `Team name: goal` bolds the team)
- Sound on/off, volume, four built-in sounds, or upload your own audio files
- Theme, countdown format (MM:SS or H:MM:SS), sign above the robot (on tap, always, or off), full screen
- Update automatically on/off
- Preview any day and time to test bells and reminders
- Ask for PIN on/off, change PIN

## Files

- `index.html` is the outer frame. It plays the sounds and listens for updates, and it never reloads.
- `board.html` is the board itself.
- `.github/workflows/notify-board.yml` runs after every push to `main`. It waits for GitHub Pages to publish,
  then sends a message to the board's ntfy.sh topic. Open boards then refresh only `board.html`, so sounds stay on.

## Notes

- Browsers block sound until someone touches the page. Tap the yellow "Tap to turn on bell sounds"
  button once after opening the board. Updates don't turn sound off again.
- Settings and uploaded sounds are saved in the browser of the device you set them on.
- If the school network blocks ntfy.sh, the board still works; it just won't refresh itself.
  Settings → Updates shows whether live updates are connected.
- A change to `index.html` itself needs one manual refresh of the page.
