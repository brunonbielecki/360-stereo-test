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

## Five tabs

| Tab | What is there |
|---|---|
| Test | The opening test and its parts: conversation, movement, body, clock, through the skull, ten points |
| Scenes | Situations around you, ten whole songs, the trench and horror |
| Stage | Twelve shows in front of you |
| Mixer | The mixing desk: fifteen songs, every instrument movable |
| Prompts | Suno prompts to copy |

Every tab works the same way: the picture, a list to pick from, and one player at the bottom.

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
- A whole instrumental house track, "Full Room": the music stays still and eleven transitions circle your head
- Seven whole UncleBrus tracks in 360: the overture "Awakening of the Stars" from the album The Last Star, "I Dance For Me", and the Floor Hum EP (Loop Theory, Concrete Trumpet, Tremor, Last Resonance, Clarinet Loop). The music stays still and only the transitions move
- Every instrument in a whole song can be moved: drag it in the picture while the song plays, and the music goes on from the new place. "Put everything back" returns to the recording
- Eleven situations around you, each with a live view from above: the middle of a live band, city, mother and child in traffic, dog and cyclist, a forest with an owl, a woodpecker and a herd of bison, concert hall, crowd, a live concert in front of the main stage, family table, a Second World War trench and horror
- A child who runs and shouts around the clock
- In front of the stage: you sit still while others perform. Twelve shows, each with a live view of the stage and the sound: a singer with a guitar, a solo pianist, jazz and rock in a pub, a gospel choir in a church, a symphony orchestra, a theatre play with walking actors, a Scottish Highland band, an a cappella quartet, a Christmas carol, opera and a church organ
- Ten points on the skull, each at 40, 80 and 120 cm
- Suno prompts: fifteen prompts for your own 360 song, with a copy button for each field and one for everything, each with an animation that shows where each part sits around the head, at the speed of the song. Drag a part in the picture, or send your layout over from the mixer, and the text of the prompt changes with it. Press play to hear the song in your layout and download it as MP3
- A mixing desk for sound engineers: fifteen songs, each split into its tracks. Drag each track around the head, use the faders, mute, solo, tone, reverb and spin, stop every track where it is with "Hold all here", switch the big room on or off, and save your mix as MP3 or WAV

The player has a position slider and buttons to go back or forward 10 seconds.

> The horror scene closes in on you with sharp strings, goes completely silent and then plays a sudden loud sound. The trench scene is a battlefield with gunfire, explosions and shouting: start at a low volume.

Tap any point, direction or clock mark to hear it. Changing the tab stops the sound.

## Make your own 360 song

[Fifteen Suno prompts](suno-prompts.md) for jazz, house, R&B, techno, electronic, drum & bass, techno jazz and orchestra, ready to copy. One of them is the prompt behind "Keep It Running", the techno track on the page.

## Files

| File | Purpose |
|---|---|
| `index.html` | English page |
| `1-conversation.mp3` to `6-ten-points.mp3` | English audio, 5:33, one file per chapter |
| `people-en.mp3` | Crowd and family table scenes |
| `places-en.mp3` | City, concert hall, traffic, dog and cyclist and running child scenes |
| `horror-en.mp3` | Horror scene |
| `concert-en.mp3` | Live concert scene |
| `forest-en.mp3` | Forest scene |
| `trench-en.mp3` | Trench scene |
| `turn-en.mp3` | Turn Around Slowly, the whole song in 360 |
| `keep-en.mp3` | Keep It Running, the whole track with 360 effects in the transitions |
| `full-en.mp3` | Full Room, the whole instrumental with 360 effects in the transitions |
| `stars-en.mp3`, `dance-en.mp3`, `loop-en.mp3`, `trumpet-en.mp3`, `tremor-en.mp3`, `last-en.mp3`, `clar-en.mp3` | The seven UncleBrus tracks with 360 effects in the transitions |
| `desk-*.mp3` | Tracks for the mixing desk, loops of 30 to 46 seconds |
| `whole-*.mp3` | Full-length tracks of the whole songs, played when you move an instrument. Constant 48 kHz frames, so the page loads them in 6-second pieces |
| `stage-*.mp3` | The twelve shows in front of the stage, one file per show |
| `band.mp3` | Inside the band scene, no words |
| `suno-prompts.md` | Suno prompts for 360 test songs |
| `version.txt` | Number of the current version; an open page checks it and reloads itself |
| `lame.js` | MP3 encoder [lamejs](https://github.com/shijinyu/lamejs), LGPL-3.0, loaded only when you download |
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
- Horror scene music: original cue by UncleBrus, sharp string strokes from real recordings (VSCO 2 Community Edition by Versilian Studios, CC0) over a dark string bed made with Suno
- Songs on the mixing desk: UncleBrus, made with Suno from the prompts on the page, split into tracks with the open BS-Roformer SW model by jarredou
- Voices and most sound effects: generated with ElevenLabs through Magnific
- Shows in front of the stage: generated with ElevenLabs through Magnific and with Google Gemini, then placed around the listener musician by musician

## License

- Page code (`index.html`): [MIT](LICENSE). Use it, change it, build on it.
- Audio and `cover.jpg`: free to play, download and share for listening tests, with credit to UncleBrus and a link to this page. For commercial use, ask first by opening an issue. Parts of the audio were made with AI tools and with the sources listed above, whose own terms also apply.
- `suno-prompts.md`: free to use, change and share, with credit to UncleBrus.

## Sound credits

The trench scene is built from real recordings, cut, layered and placed around the head. Most come from [Freesound](https://freesound.org).

| Sound | Author | License |
|---|---|---|
| Spitfires and Messerschmitt Bf 109: [142902](https://freesound.org/s/142902/), [142901](https://freesound.org/s/142901/) | Fight2FlyPhoto | CC BY 3.0 |
| T-26 tank: [329800](https://freesound.org/s/329800/) | greatmganga | CC0 1.0 |
| Chieftain tank: [368666](https://freesound.org/s/368666/) | nicStage | CC BY 4.0 |
| Maxim machine gun: [160771](https://freesound.org/s/160771/) | poissonmort | CC BY 4.0 |
| Heavy machine gun, gunfire, artillery, bullet: [183656](https://freesound.org/s/183656/), [205588](https://freesound.org/s/205588/), [182822](https://freesound.org/s/182822/), [855248](https://freesound.org/s/855248/) | qubodup | CC0 1.0 |
| M1 Garand: [386842](https://freesound.org/s/386842/) | nioczkus | CC0 1.0 |
| Explosions: [262436](https://freesound.org/s/262436/) | The_Sound_Side | CC0 1.0 |
| Explosions: [352143](https://freesound.org/s/352143/) | unfa | CC0 1.0 |
| Explosion crack: [251617](https://freesound.org/s/251617/) | bmlake | CC BY 3.0 |
| Distant front, a military exercise: [64647](https://freesound.org/s/64647/) | juskiddink | CC BY 4.0 |
| Shells flying overhead: [486035](https://freesound.org/s/486035/), [675586](https://freesound.org/s/675586/) | craigsmith | CC0 1.0 |
| Shells flying away: [184365](https://freesound.org/s/184365/) | qubodup | CC0 1.0 |
| Groans and screams: [413181](https://freesound.org/s/413181/), [631835](https://freesound.org/s/631835/) | micahlg, tim.kahn | CC0 1.0, CC BY 4.0 |
| Soldier shouts: [800876](https://freesound.org/s/800876/), [800874](https://freesound.org/s/800874/), [814226](https://freesound.org/s/814226/), [814223](https://freesound.org/s/814223/), [800860](https://freesound.org/s/800860/), [800863](https://freesound.org/s/800863/), [800866](https://freesound.org/s/800866/), [800868](https://freesound.org/s/800868/), [800872](https://freesound.org/s/800872/), [814222](https://freesound.org/s/814222/) | TyrantTim | CC0 1.0 |
| "Go! Go! Go!" and "Move!": [402644](https://freesound.org/s/402644/), [458073](https://freesound.org/s/458073/) | theuncertainman | CC BY 4.0 |
| Heavy boots: [556002](https://freesound.org/s/556002/), [548384](https://freesound.org/s/548384/) | Nox_Sound | CC0 1.0 |
| Soldier's gear: [478382](https://freesound.org/s/478382/) | elonen | CC0 1.0 |
| Heavy breathing: [181954](https://freesound.org/s/181954/) | klankbeeld | CC BY 4.0 |
| Falling mud: [389455](https://freesound.org/s/389455/) | lzmraul | CC0 1.0 |
| Falling dirt and gravel: [477396](https://freesound.org/s/477396/), [384880](https://freesound.org/s/384880/) | nuFF3, ali-6868 | CC BY, CC0 1.0 |
| Brass casings: [441809](https://freesound.org/s/441809/) | FST180081 | CC BY 4.0 |
| Rifle bolt | DoctorBoomstick, via [CC-Sounds](https://github.com/Fris0uman/CDDA-Soundpacks) | CC BY 4.0 |

Bullet cracks and ringing ears are synthesized.

The horror scene uses these recordings:

| Sound | Author | License |
|---|---|---|
| Footsteps on a creaking wooden floor: [480670](https://freesound.org/s/480670/) | craigsmith | CC0 1.0 |
| Heavy breathing: [482827](https://freesound.org/s/482827/) | craigsmith | CC0 1.0 |
| Creaking door: [553251](https://freesound.org/s/553251/) | NachtmahrTV | CC0 1.0 |
