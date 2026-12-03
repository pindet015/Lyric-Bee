# Changelog

All notable changes to Lyric Bee are listed here. The project follows [Semantic Versioning](https://semver.org/): a new feature raises the middle number, a fix raises the last number.

## [1.3.0] - 2026-12-03

### Changed
- When the timer reaches zero, the buzzer no longer plays. The timer music keeps going and fades out over about a second and a half, so the end of the countdown no longer sounds like a wrong answer.
- The ticking clock used when there is no timer music also ends without an extra sound.
- The buzzer is now heard only when the host presses **Wrong**.

## [1.2.0] - 2026-12-03

### Added
- A draggable black cursor on the waveform. Click or drag anywhere to move it, and the music plays from that point on release.
- **Play from cursor**, **Set start at cursor**, and **Set stop at cursor** buttons.
- A cursor time readout above the waveform.
- A "Play when I release the cursor" option.

### Changed
- Trimming is now done with the START and STOP flags at the top of the waveform, so the rest of the waveform is free for moving the cursor.
- The waveform is taller (140 px).

## [1.1.0] - 2026-12-03

### Added
- **Save and move your show** panel on the Setup tab.
- **Download playable file (.html)** packs the game and all your music into one file that opens on any computer.
- **Download backup (.json)** saves the show data as a text file.
- **Import a show file** restores a `.json` backup or a playable `.html`.
- A size readout for the packed music.

## [1.0.0] - 2026-12-03

### Added
- First release.
- Stage, Songs, and Setup tabs.
- Song upload by file chooser or drag and drop, with a waveform trimmer.
- Lyrics with `[bracketed]` hidden words, shown as blanks, with optional typed answers.
- Intro song and timer music uploads, with a built-in fanfare and ticking clock as defaults.
- Countdown ring, configurable from 3 to 60 seconds.
- One to six contestants with turn order and scoring, and a final scoreboard.
- Shuffle and manual song ordering.
- Automatic saving of songs and settings in the browser.
- A built-in demo song.
- Light and dark themes.

[1.3.0]: #130---2026-12-03
[1.2.0]: #120---2026-12-03
[1.1.0]: #110---2026-12-03
[1.0.0]: #100---2026-12-03
