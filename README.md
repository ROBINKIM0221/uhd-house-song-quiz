# UHD House Song Quiz

A self-service chant quiz web app built for **Ulsan HD FC's home-game booth event** (K League). Fans hear a disguised Ulsan HD chant and pick the song.

**Live:** https://robinkim0221.github.io/uhd-house-song-quiz/

## How it was used

- Ran on a tablet at the booth. Participants played it themselves; staff only explained the rules and recorded points.
- About 15 seconds per participant on average, which helped the booth event reach the club's 500-participant goal.
- Correct answer → 3 points, wrong or no answer → 1 point. Team points were tallied by staff on paper and a whiteboard.

## How it works

- Plays a chant clip for up to 15 seconds; five choices are visible from the start, so fans who know the song can answer early.
- After the clip, a large 5-second countdown appears; no answer counts as wrong.
- The result screen shows the points and the right answer, then returns to the start after 12 seconds.
- Keeps working without internet once opened (service-worker cache) and keeps the screen awake (Wake Lock).
- Hidden staff settings (press and hold the title for 2 seconds): clip length, answer time, audio check, cache refresh.

## Development

No build step; the files are served as they are.

    npm test                      # tests for the quiz logic
    npx --yes serve -l 5173 .     # run locally

| File | Role |
|---|---|
| `js/songs.js` | data for the five songs |
| `js/quiz.js` | shuffling, choices, scoring (pure functions) |
| `js/audio.js` | audio playback, fallback demo tone |
| `js/app.js` | state machine, DOM, timers, settings, Wake Lock |
| `sw.js` | offline cache |

To change colors, edit the `:root` variables at the top of `css/style.css`. To replace the audio, see `audio/README.md`.
