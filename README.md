# 360 Stereo Test

A binaural headphone test with an interactive map of the head and body. Put on headphones, close your eyes and guess where each sound is.

![Cover](cover.jpg)

**Try it: https://brunonbielecki.github.io/360-stereo-test/**

## Free to test

The project is open and free. You need headphones or earbuds and a browser; nothing to install and no account.

1. Open the page and play the opening test.
2. Close your eyes and point at each sound before you look at the map.
3. [Tell me how it sounds](https://github.com/brunonbielecki/360-stereo-test/issues/new?title=How%20it%20sounds%20on%20my%20headphones&body=%2A%2AHeadphones%20or%20earbuds%3A%2A%2A%0A%0A%2A%2ADevice%20and%20browser%3A%2A%2A%0A%0A%2A%2AWhat%20sounded%20real%20%28scene%20and%20place%29%3A%2A%2A%0A%0A%2A%2AWhat%20did%20not%20%28front%2C%20back%2C%20above%2C%20voices%2C%20music%29%3A%2A%2A%0A%0A%2A%2AOne%20thing%20to%20add%20or%20change%3A%2A%2A%0A): your headphones, what felt real and what did not. Sending feedback needs a free GitHub account.

Results from many different ears and headphones help most, especially for front, back and above.

## What it does

- A conversation from eight directions around you
- A person who walks up from 120 to 40 cm, strolls, jumps and rides a bicycle
- Sounds from the ground up, and a cricket that moves from your palm to your ear
- A storm with seven lightning strikes from different sides
- Birds that fly around and above your head, with audible wing beats
- A clock with 60 marks, one tick every 6 degrees
- Sounds that enter one ear, cross the skull and leave through the other
- A whole song, "Turn Around Slowly", with a baritone on your right, a falsetto on your left, drums and bass in front, and the rest of the band circling your head
- A whole techno track, "Keep It Running": the music stays in front, and in nine transitions extra effects run around your head, with a rising sweep before the last big drop
- Eleven situations around you, each with a live view from above: the middle of a live band, city, mother and child in traffic, dog and cyclist, a forest with an owl, a woodpecker and a herd of bison, concert hall, crowd, a live concert in front of the main stage, family table, a Second World War trench and horror
- A child who runs and shouts around the clock
- In front of the stage: you sit still while others perform. Twelve shows, each with a live view of the stage and the sound: a singer with a guitar, a solo pianist, jazz and rock in a pub, a gospel choir in a church, a symphony orchestra, a theatre play with walking actors, a Scottish Highland band, an a cappella quartet, a Christmas carol, opera and a church organ
- Ten points on the skull, each at 40, 80 and 120 cm
- Suno prompts: seven prompts for your own 360 song, with a copy button for each field and one for everything, each with an animation that shows where each part sits around the head, at the speed of the song
- A mixing desk for sound engineers: the seven songs made from the Suno prompts, each split into its tracks, or up to six audio files of your own, which never leave your device. Drag each track around the head, use the faders, mute, solo, tone, reverb and spin, and save your mix as WAV

Every player has a position slider and buttons to go back or forward 10 seconds.

> The horror scene goes completely silent and then plays a sudden loud sound. The trench scene is a battlefield with gunfire, explosions and shouting: start at a low volume.

Tap any point, direction or clock mark to hear it.

## Make your own 360 song

[Seven Suno prompts](suno-prompts.md) for jazz, house, R&B, techno, electronic and drum & bass, ready to copy. One of them is the prompt behind "Keep It Running", the techno track on the page.

## Files

| File | Purpose |
|---|---|
| `index.html` | English page |
| `1-conversation.mp3` to `6-ten-points.mp3` | English audio, 5:33, one file per chapter |
| `people-en.mp3` | Crowd and family table scenes |
| `places-en.mp3` | City, concert hall, traffic, dog and cyclist, running child and horror scenes |
| `concert-en.mp3` | Live concert scene |
| `forest-en.mp3` | Forest scene |
| `trench-en.mp3` | Trench scene |
| `turn-en.mp3` | Turn Around Slowly, the whole song in 360 |
| `keep-en.mp3` | Keep It Running, the whole track with 360 effects in the transitions |
| `desk-*.mp3` | Tracks for the mixing desk, loops of about 45 seconds |
| `stage-*.mp3` | The twelve shows in front of the stage, one file per show |
| `band.mp3` | Inside the band scene, no words |
| `suno-prompts.md` | Suno prompts for 360 test songs |
| `cover.jpg` | Cover image |

The page is a single HTML file with no build step. It loads its audio with `fetch`, so open it through a web server, not by double-clicking the file. To run it locally:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

To get one audio file, join the chapters:

```bash
cat [1-6]-*.mp3 > test360-en.mp3
```

## How the sound is made

The mixing desk is the one live part: it places the tracks in real time with the Web Audio panner of your browser, plus a little extra left-right and front-back contrast. Everything else is rendered in advance, as described here.

Each sound is filtered with measured head-related transfer functions, then mixed dry and close, like in a film, with only a trace of room sound. Voices have no room sound at all: they are cleaned, compressed and placed by the difference between the two ears, like a radio voice close to the microphone. Background sounds dip while someone speaks. Sounds inside the head are mixed as muffled mono. Front, back, up and down depend on the shape of your own ears, so they are harder to tell apart than left and right. Sounds behind you are aimed at neck height, with extra bass and a slow sway.

## Credits

- Concept and production: UncleBrus
- Head-related transfer functions: MIT KEMAR data set, Bill Gardner and Keith Martin, MIT Media Lab
- Band scene: original composition, played with instrument samples from GeneralUser GS by S. Christian Collins
- "Turn Around Slowly": UncleBrus, made with Suno, placed around the listener from its separate tracks
- "Keep It Running": UncleBrus, made with Suno; the 360 effects are added on top of the finished song
- Songs on the mixing desk: UncleBrus, made with Suno from the prompts on the page, split into tracks with the open BS-Roformer SW model by jarredou
- Voices and most sound effects: generated with ElevenLabs through Magnific
- Shows in front of the stage: generated with ElevenLabs through Magnific and with Google Gemini, then placed around the listener musician by musician

## License

- Page code (`index.html`): [MIT](LICENSE). Use it, change it, build on it.
- Audio and `cover.jpg`: free to play, download and share for listening tests, with credit to UncleBrus and a link to this page. For commercial use, ask first by opening an issue. Parts of the audio were made with AI tools and with the sources listed above, whose own terms also apply.
- `suno-prompts.md`: free to use, change and share, with credit to UncleBrus.

## Sound credits

The trench scene uses these recordings, cut, layered and placed around the head. Most were collected in [CC-Sounds](https://github.com/Fris0uman/CDDA-Soundpacks).

| Sound | Author | License |
|---|---|---|
| Explosions | [unfa](https://freesound.org/people/unfa/sounds/352143/) | CC0 1.0 |
| Explosion crack | [bmlake](https://freesound.org/people/bmlake/sounds/251617/) | CC BY 3.0 |
| M1 Garand | [battlestar10](https://soundbible.com/1666-M1-Garand-Gunfire.html) | CC BY 3.0 |
| Rifle shot in the machine gun bursts | [Mike Koenig](https://soundbible.com/1998-Gun-Fire.html) | CC BY 3.0 |
| Outdoor rifle shots, rifle bolt | DoctorBoomstick, via CC-Sounds | CC BY 4.0 |
| Brass casings | [FST180081](https://freesound.org/people/FST180081/sounds/441809/) | CC BY 4.0 |
| Steps in mud | duckduckpony ([1](https://freesound.org/s/204017/), [2](https://freesound.org/s/204035/), [3](https://freesound.org/s/204034/), [4](https://freesound.org/s/204033/), [5](https://freesound.org/s/204032/)) | CC BY |
| Steps on dirt, falling earth | [nuFF3](https://freesound.org/s/477396/) | CC BY |
| Falling gravel | [ali-6868](https://freesound.org/s/384880/) | CC0 1.0 |
| Heavy breathing | [klankbeeld](https://freesound.org/people/klankbeeld/sounds/181954/) | CC BY 4.0 |
| Distant screams | [tim.kahn](https://freesound.org/people/tim.kahn/sounds/631835/) | CC BY 4.0 |
| Grunts | [micahlg](https://freesound.org/people/micahlg/sounds/413181/) | CC0 1.0 |

The tanks and planes are AI-generated sound effects, the soldiers' lines are spoken by the open Kokoro voice model, and the shell whistles, bullet cracks and ringing ears are synthesized.
