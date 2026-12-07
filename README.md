# Carillon 3D

**v1.0** — a working 3D carillon, and a wooden music box, in a single HTML file
(three.js r128 from CDN). Load a MIDI file or type notes in a simple text notation and
watch the instrument play it: batons go down, wires pull, clappers strike the bells; or
the music box drum turns and its pins pluck the steel comb.

**Live:** https://droogia.github.io/carillon/

Open `carillon.html` in Chrome, Edge or Firefox (locally or via GitHub Pages). It needs
internet access on first load for three.js and the fonts; everything else runs in the
browser and nothing is uploaded anywhere.

## Usage

1. Load music: **Open MIDI or .txt**, drop a file anywhere on the page, pick one of the
   **Examples**, or type notation in the text box and press **Load text**.
2. Press **Play** (or the space bar). Click the progress bar to seek.
3. Click any bell, baton or comb tooth to play it by hand.

**View:** drag to orbit, right-drag (or Shift + drag) to pan, wheel or pinch to zoom.
Hover a bell, baton or tooth to see its note name.

## Instruments

a) **Carillon**
   - bronze bells in tiers on a wooden frame, inside a stone belfry at dusk
   - baton clavier (naturals in front, sharps raised behind), wires to each clapper through a roller board
   - on every note: baton pressed, wire lights up, clapper swings and hits the bell, the bell glows and shakes slightly
   - sound: minor-third bell partials (hum, prime, tierce, quint, nominal and uppers) plus a strike transient; low bells ring longer

b) **Music box**
   - honey-wood case with trim, brass feet, plaque and keyhole; open lid with a velvet lining and a heart
   - brass drum whose pins are placed from the loaded song, so the drum really carries that tune; upcoming pins roll over the top toward the comb
   - steel comb: long teeth for low notes, short for high ones, lead weights under the bass teeth; a plucked tooth is pushed, released, vibrates and glows
   - spring barrel, governor fan and winding crank, which move during playback and follow the speed
   - sound: cantilever-tine partials (1, 6.27, 17.55) with a short pluck click

## Range

a) **Fit the song** (default): the bells / teeth are built to cover the song's notes,
   rounded to whole octaves, at least two octaves.

b) **Standard range**: carillon 4 octaves (C3–C7, 49 bells), music box 3 octaves
   (C4–C7, 37 teeth). Notes outside are folded in by octaves.

**Transpose** shifts everything by semitones and rebuilds the instrument if needed.

## MIDI files

- Formats 0 and 1, PPQ and SMPTE timing, tempo changes, running status.
- Each channel gets a checkbox; channel 10 (drums) starts unticked.
- Note lengths are ignored: a bell or tooth is struck once and rings on its own.

## Text notation

Every step lasts the same time, because a bell's ring cannot be shortened.

| Write | Meaning |
|---|---|
| `;` | ends a time step |
| `,` or space | joins notes into a chord |
| `;;` (empty step) | rest; `-` or `r` also mean rest |
| `C3` `D#2` `Gb3` `Bb4` | notes, sharps `#` and flats `b` |
| `tempo=90` | steps per minute (otherwise the **Steps/min** box) |
| `//` | comment to the end of the line |

If the text has no `;` at all, each line is one step. The octave menu chooses whether
middle C is **C4** (MIDI 60, default) or **C3**.

Example:

```
C3,E3,G3; G2;; D#2, F#3; Gb3;
```

## Controls

- **Speed** 25–200 %, **Volume**, **Reverb**
- **Wires** on/off (carillon), **Auto-rotate**
- **Panel** hides the side panel for a full view
- **Space** — play / pause

## Version history

- **v1.0** — first release: 3D carillon with baton clavier and wires, music box with song-driven drum pins and vibrating comb, MIDI and text-notation loading, synthesized bell and tine sounds, fit-the-song or standard ranges, transpose, speed, click-to-play.

## License

MIT, see [LICENSE](LICENSE).
