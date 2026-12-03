# Lyric Bee

A "Singing Bee" style lyrics game that runs in a single HTML file. Upload your own songs, trim the clip, hide the words, and let contestants sing the missing lyrics before the clock runs out.

No install, no build step, no server, no account. Open the file in a browser and play.

**Current version:** 1.3.0 &nbsp;|&nbsp; See the [changelog](CHANGELOG.md) for every release.

## How a round works

1. The intro song plays when you start the show.
2. The trimmed song clip plays while the lyrics are on screen with the missing words blanked out.
3. The music stops right before the blanks. The timer music and countdown begin.
4. The contestant sings the missing words. Typing the words is optional.
5. The host presses **Correct** or **Wrong**. The answer is revealed, the score updates, and the next contestant is up.
6. After the last song, the final scores are shown.

## Quick start

1. Download `lyric-bee.html` and open it in Chrome, Edge, Safari, or Firefox.
2. Go to the **Songs** tab and add one or more audio files (drag them in or choose them).
3. Select a song, trim the clip, and type the lyrics with the words to hide in `[square brackets]`.
4. Go to the **Stage** tab and press **Start the show**.

A short demo song ("Twinkle, Twinkle") is included so you can try a round before adding your own.

## Features

- **Your own songs.** Upload mp3, wav, m4a, ogg, flac, and any other format your browser can play.
- **Visual trimming.** A waveform editor with draggable START and STOP flags.
- **Draggable cursor.** Click or drag anywhere on the waveform to move the black cursor and play from that point. Use **Set start at cursor** and **Set stop at cursor** to trim precisely.
- **Hide any words.** Put the words to sing in `[square brackets]`. A line can have several blanks, and lyrics can span several lines.
- **Intro song and timer music.** Upload your own, or use the built-in fanfare and ticking clock. Timer music loops if it is shorter than the countdown and fades out when time is up.
- **Contestants and scoring.** One to six contestants, turn by turn, one point per correct answer.
- **Optional typed answers.** Each blank becomes a text box during the singing phase. Matching ignores case, accents, and punctuation.
- **Hear the original.** After the answer, replay the song to settle disputes.
- **Shuffle** the song order for each show, or reorder songs yourself.
- **Save and move your show.** Pack everything, including your music, into one file and copy it to another PC.
- **Works offline.** Everything is in the one file. Only the fonts come from Google Fonts and fall back to system fonts when offline.

## Writing lyrics

Put the words the contestant must sing inside square brackets. The music stops right before them.

```
Twinkle, twinkle, [little star]
How I wonder what you are
```

Rules of thumb:

- Songs with no `[brackets]` are skipped in the show and flagged in the song list.
- Leave a blank line to add vertical space between verses.
- Keep the hidden part to a few words so the contestant has a fair chance in the time given.
- Set the clip to stop exactly where the hidden words begin.

## Trimming a song

In the **Songs** tab, select a song to open the editor.

| Control | What it does |
| --- | --- |
| START and STOP flags (top of the waveform) | Drag to set where the clip begins and ends |
| Anywhere else on the waveform | Moves the black cursor and plays from there |
| Play clip | Plays from START to STOP |
| Play from cursor | Plays from the cursor to the end of the song |
| Hear what follows | Plays the 8 seconds after STOP, to check the lyrics |
| Set start at cursor / Set stop at cursor | Sets the trim point at the cursor position |
| Start and Stop number boxes | Fine-tune in tenths of a second |
| Play when I release the cursor | Turn off to position the cursor without playing |

## Setup options

| Setting | Notes |
| --- | --- |
| Intro song | Plays when the show starts. Empty uses a built-in fanfare. |
| Timer music | Plays while contestants sing. Empty uses a ticking clock. |
| Seconds to sing | 3 to 60 seconds, default 10. |
| Contestants | 1 to 6 names. Scores reset at the start of every show. |
| Shuffle | Randomises the song order each show. |

## Saving and moving your show to another PC

Your songs, trim points, lyrics, intro, timer music, and settings are saved in your browser automatically. Browser storage stays on one computer, so to move a show use the **Save and move your show** panel on the **Setup** tab.

| Button | What you get | Best for |
| --- | --- | --- |
| Download playable file (.html) | `lyric-bee-show.html`, a complete copy of the game with your music built in | Moving to another PC. Copy this one file and double-click it. |
| Download backup (.json) | `lyric-bee-show.json`, a text file with the same show data | Keeping a backup. It cannot play on its own. |
| Import a show file | Loads a `.json` backup or a playable `.html` into the game | Restoring a backup. It replaces the current show. |

Things to know:

- The packed file is about 1.3 times the size of your music. The panel shows the total.
- Scores and show progress are not saved.
- Open the game from a saved file on your computer before pressing the download buttons. Browsers block file downloads when a page is shown inside another app's preview.

## Browser support

Any current desktop or mobile browser with Web Audio and IndexedDB: Chrome, Edge, Safari, and Firefox. Browsers only allow sound after a click or tap, so the first press of **Start the show** unlocks the audio.

## Hosting on GitHub Pages

1. Create a repository and add `lyric-bee.html`. Rename it to `index.html` if you want the site at the root.
2. In the repository, open **Settings**, then **Pages**.
3. Choose **Deploy from a branch**, select your main branch and the root folder, and save.
4. Your game appears at `https://<your-username>.github.io/<repository-name>/`.

Visitors upload their own music in their own browser. Nothing is sent to a server.

## Music and copyright

Lyric Bee ships with no copyrighted music. The demo melody is a traditional public-domain tune generated in the browser.

You are responsible for the music you load. Do not commit songs, or exported `lyric-bee-show.html` and `lyric-bee-show.json` files that contain songs, to a public repository unless you own the rights or they are licensed for redistribution.

## Project layout

```
lyric-bee.html   the whole game: HTML, CSS, and JavaScript in one file
README.md        this file
CHANGELOG.md     release history
```

## How it works

- **Audio.** Songs are decoded with the Web Audio API. Trimming plays a slice of the decoded audio, so the file itself is never cut.
- **Storage.** Show data and the original audio bytes are kept in the browser's IndexedDB.
- **Export.** The playable `.html` is the game's own source plus a JSON block holding the show. On first open, the game loads that block into the browser's storage.
- **No dependencies.** There are no frameworks or libraries. The page uses only Google Fonts for typefaces.

## Version history

| Version | Date | Highlights |
| --- | --- | --- |
| 1.3.0 | 2026-12-03 | Timer music fades out when time is up; the buzzer is gone |
| 1.2.0 | 2026-12-03 | Draggable cursor on the waveform, set start and stop at the cursor |
| 1.1.0 | 2026-12-03 | Save and move your show: playable `.html` export, `.json` backup, import |
| 1.0.0 | 2026-12-03 | First release |

Full details are in [CHANGELOG.md](CHANGELOG.md).

## Contributing

Issues and pull requests are welcome. The whole app lives in one file, so keep changes self-contained, avoid adding external dependencies, and test with both a short and a long audio file.

## License

Add a license file before publishing. [MIT](https://choosealicense.com/licenses/mit/) is a common choice for a project like this.
