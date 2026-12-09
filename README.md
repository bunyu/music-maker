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

For developers: each game type after World 3 is an entry in `TYPES` in `missions/index.html` (the comment above it lists the hooks: `start`, `draw`, `result`, and optional `input`, `key`, `down`, `open`, `stop`, `done`). A world is data in `WORLDS`; `label` names its missions and `party: true` opens every game without stars. Add `?test` to the URL to expose the game state as `window.__abm` for browser tests.

`missions/index.html` is a game built on the same hand tracking and plucked-string sound. Each mission earns up to 3 stars, and a star unlocks the next one.

**World 1: The Garage Stage**

1. **First Groove** – gems slide down four air strings; pluck each one as it reaches the gold line.
2. **Echo Echo** – the band plays a short tune, you copy it. Five rounds, each one note longer.
3. **Lo-fi Layers** – record bass, keys and bells over a looping lo-fi beat to build your own track.
4. **Double Time** – a faster rhythm with twin gems to pluck with both hands.
5. **Garage Gig** – a longer show that is filmed as you play; watch and save your music video at the end.

**World 2: World Tour** – five stops (Cairo, San Juan, Kyoto, Chicago, Bali), each with its own scale, beat and instrument sound (oud, guitar, koto, electric guitar, gamelan), a short fact card, and a 2-bar solo at the end.

**World 3: Code Breaker** – five vaults locked by a hidden tune. Listen, play a guess, and use the clues (↑ higher, ↓ lower, ✓ right, or gold and silver dots in the Safe) to crack it in as few guesses as you can.

**World 4: Drum Room** – four drum pads (kick, snare, hi-hat, tom) on the gold line. Hit a pad by moving your hand down through the line over it. Rock Beat, Hi-hat Hero (two pads at once), Tom Fill, Beat Lab (record your own beat in 3 layers and save it as WAV) and a filmed Drum Solo Show.

**World 5: Sound Lab** – a theremin: hand height sets the pitch (C3 at the bottom to C6 at the top) and, with two hands, the left one sets the volume. The note and its frequency in hertz show as you play. Find and hold notes (High and Low), jump octaves and see the frequency double (Octave Jump), follow a sliding siren, and play a whole tune.

**World 6: Melody Painter** – a playhead crosses a canvas of 8 notes by 16 steps; the height of your hand paints the tune, which then plays back. Paint a Mountain, a Staircase and Ocean Waves over a faint guide, paint the shape of a tune you only hear, and a Free Painting you can save as WAV.

**World 7: Concert Hall** – you conduct: each down-and-up stroke is one beat and the orchestra plays the next note. Your speed sets the tempo (shown in BPM), the size of the stroke sets the volume, and where you conduct chooses strings (left), woodwinds (middle) or brass (right). Lullaby, The Chase and Full Orchestra.

**World 8: Ear Academy** – ten listening questions per class; the strings are the answer buttons. Which String?, Higher or Lower?, Happy or Sad? (major or minor), How Many Notes? and Same or Different?. "Hear it again" (H) replays the question.

**World 9: Story Studio** – make the music for an original story, The Lantern Dragon, set at the Mid-Autumn Festival: four scenes, each with its own scale, instrument and beat. The Premiere plays the whole story with your music and films it so you can save the video.

**World 10: Dance Floor** – Body Beat: pose cards fall to the gold line; strike the pose on the beat (hands up, left hand up, right hand up, clap). The camera tracks the whole body with MediaPipe Pose Landmarker. Keys: ← ↑ ↓ →.

**Party: Band Battle** – two players on one device, always open: one makes up a tune, the other copies it, and the tunes get longer each round. A good copy scores for the copier, a wrong note scores for the maker. String Battle and Drum Battle; pick the opponent from the players list or play a Guest.

The first mission of each world is open from the start; the map has a shortcut to each world.

**Players, levels and timing**

- **Who's playing?** Each player has their own stars, level, play mode and timing. Add, rename or remove players on the map; each player's star total shows next to their name. Progress saved before players existed belongs to the first player.
- **Level:** Easy is 20% slower, gives more time to hit a gem, turns twin gems into single gems, plays Echo tunes more slowly and gives 2 more guesses (and listens) in Code Breaker. Hard is 15% faster, with tighter timing and one guess and one listen fewer. The level also sets how close a note must be in the Sound Lab and Melody Painter, the tempo margin in the Concert Hall, the replays in the Ear Academy and the tune lengths in Band Battle.
- **Check my timing:** in the intro of a rhythm mission or Lo-fi Layers. Twelve gems fall on the beat; the game measures how late the player's plucks arrive (the camera adds a delay) and allows for it from then on. It is saved for each player and each play mode.
- **Solo:** notes on the beat score more than notes between beats, each new string earns a bonus, the same string more than 3 times in a row scores nothing, and only 8 notes a bar count.
- **Lo-fi Layers** ends with your track mixed into a WAV file to play back and save.

**Play it:** open `missions/` on the GitHub Pages site, or open `missions/index.html` in Chrome. Mouse, touch and the D F J K keys work too. Progress is saved in the browser.
