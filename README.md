# Music Maker

**Created by: Hashem Al-Ghaili**

Stretch strings in the air, give each one an instrument, and play them with your fingers.
A single-page, camera-tracked instrument that runs entirely in the browser.

**Play it:** https://hashem-al-ghaili.github.io/music-maker/

## How it works

- **Stretch** – pinch thumb to index finger on both hands, pull apart, let go. A string stays where you left it.
- **Choose** – pick one of 24 instruments and a tone (major, minor, pentatonic, blues, dorian, hijaz).
- **Play** – sweep a fingertip across a string. Add a beat, loop your own layers, and record the result as video, MP3 or WAV.

No camera? Choose "Play with the mouse instead" on the start screen.

## Notes

- Use Chrome or Edge. The camera needs a secure (https) page, which GitHub Pages provides.
- Hand tracking uses MediaPipe Hand Landmarker, loaded from a CDN on first use.
- All sound is synthesised in the browser; there are no audio samples.
- MP3 export uses [lamejs](https://github.com/zhuker/lamejs) (LGPL-3.0), embedded in the page.

## Air Band Missions (kids' game, ages 8–12)

`missions/index.html` is a game built on the same hand tracking and plucked-string sound. Each mission earns up to 3 stars, and a star unlocks the next one.

**World 1: The Garage Stage**

1. **First Groove** – gems slide down four air strings; pluck each one as it reaches the gold line.
2. **Echo Echo** – the band plays a short tune, you copy it. Five rounds, each one note longer.
3. **Lo-fi Layers** – record bass, keys and bells over a looping lo-fi beat to build your own track.
4. **Double Time** – a faster rhythm with twin gems to pluck with both hands.
5. **Garage Gig** – a longer show that is filmed as you play; watch and save your music video at the end.

**World 2: World Tour** – five stops (Cairo, San Juan, Kyoto, Chicago, Bali), each with its own scale, beat and instrument sound (oud, guitar, koto, electric guitar, gamelan), a short fact card, and a 2-bar solo at the end.

**World 3: Code Breaker** – five vaults locked by a hidden tune. Listen, play a guess, and use the clues (↑ higher, ↓ lower, ✓ right, or gold and silver dots in the Safe) to crack it in as few guesses as you can.

The first mission of each world is open from the start.

**Play it:** open `missions/` on the GitHub Pages site, or open `missions/index.html` in Chrome. Mouse, touch and the D F J K keys work too. Progress is saved in the browser.
