# Silly visual timers

Picture-only timers for young kids. Each timer is one HTML file with no build step and no downloads, made for an iPhone or iPad browser.

| Timer | File | What happens |
|---|---|---|
| Tooth brushing (2 min) | `brushing/index.html` | A cartoon boy brushes along beside Chompy the party dinosaur, has sugar bugs on every tooth. The toothbrush scrubs one corner of the mouth at a time (30 seconds each), and the bugs float away in bubbles. When all four rainbow bars are full, Chompy dances and confetti falls. |
| Deep breaths | `breathing/index.html` | Added in its own pull request; the launcher already has its tile. |

## Controls
- Big green button: start. During brushing it becomes pause.
- Speaker button (top right): sound on or off. The choice is remembered.
- House button (top left): back to all timers. It hides while brushing so it can't be tapped by accident.

## Testing tip
Add `?secs=20` to the address to make a run last 20 seconds instead of 2 minutes.

## Notes
- Sound is set to play even when an iPhone is on silent (not yet checked on every iOS version).
- The screen is kept awake during brushing where the browser supports it.
