# 360 Stereo Test

A binaural headphone test with an interactive map of the head and body. Put on headphones, close your eyes and guess where each sound is.

![Cover](cover.jpg)

## What it does

- A conversation from eight directions around you
- A person who walks up from 120 to 40 cm, strolls, jumps and rides a bicycle
- Sounds from the ground up, and a cricket that moves from your palm to your ear
- A storm with seven lightning strikes from different sides
- Birds that fly around and above your head, with audible wing beats
- A clock with 60 marks, one tick every 6 degrees
- Sounds that enter one ear, cross the skull and leave through the other
- People all around you in a crowd, at a disco and at a family table, each at one of 60 marks, with a live view from above
- Ten points on the skull, each at 40, 80 and 120 cm

Tap any point, direction or clock mark to hear it. Then play the guessing game: ten sounds from random places, a score out of ten, and a hint about what you mix up. A quick check first makes sure your headphones are on the right way.

## Files

| File | Purpose |
|---|---|
| `index.html` | English page |
| `test360-en-part1.mp3` to `part4` | English audio, 5:33, split into four parts that the page joins |
| `people-en.mp3` | Crowd, disco and family table scenes |
| `quiz.mp3` | Sounds for the guessing game and the headphone check |
| `pl/` | Polish page and audio, 5:33 |
| `cover.jpg` | Cover image |

The page is a single HTML file with no build step. It loads its audio with `fetch`, so open it through a web server, not by double-clicking the file. To run it locally:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

To get one audio file, join the parts:

```bash
cat test360-en-part*.mp3 > test360-en.mp3
```

## How the sound is made

Each sound is filtered with measured head-related transfer functions, then placed in a simulated room with early reflections. Sounds inside the head skip the room and are mixed as muffled mono. Front, back, up and down depend on the shape of your own ears, so they are harder to tell apart than left and right.

## Credits

- Concept and production: UncleBrus
- Head-related transfer functions: MIT KEMAR data set, Bill Gardner and Keith Martin, MIT Media Lab
- Voices and most sound effects: generated with ElevenLabs through Magnific
