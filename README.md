# Arctic Scream VIBE

**Long dark screaming ambient from the frozen Arctic, as a native firmware for VIBE FM:** a plugin in your DAW
(VST3 / AU / CLAP through VIBE FM VST), a page in your browser (the Playground) and an instrument on the VIBE FM
hardware. Built with the VIBE FM SDK.

![Arctic Scream VIBE in the VIBE FM SDK's emulator: HOME's four tracks on the display, the demos A1 to A6 on the six keys](docs/arctic-scream-vibe-emulator.png)

It is [Arctic Scream](https://github.com/PolarPatch/Arctic-scream-FM-1) for the M-VAVE FM-1, the same engine and the
same version (2.0), with what the FM-1 cannot do:

- **Sound in.** IN 1 / IN 2 (a microphone, a line, a guitar) through the **VOICE**, a horror voice (PITCH down,
  RING, GROWL), into **Holvut's strings**: the feedback loop hears your voice and grows its howl out of it. Into the mix
  and SPACE, DELAY and GRAIN too.
- **Long samples.** Four slots of ~95 seconds each (the FM-1 has 6.6 s): **record** the input into a slot, or **load a
  WAV** from the VIBE's card, a USB stick or the plugin's folder (any rate, 8 to 32 bit or float, mono or stereo), or
  drop one onto the plugin's window.
- **Six demos on K1 .. K6**: A1 MANDALORIA, A2 WHITEOUT, A3 NIGHT TERROR, A4 AURORA, A5 III and A6 BIEGGA, named on
  the display while they play.
- **The 16 pads**: the tracks, the projects A .. D, DICE's eight moods, and under a held button the FM-1's key layers
  (mutes and solos, the slots, the sequencer's tools, the performance tricks, GENERATE, ACCIDENT).
- **The big display**: HOME's four tracks and their waves over the night sky, out to the edges, in Arctic Scream's own
  pixel look.
- **The DAW**: the input's and the VOICE's settings are automatable parameters; the projects, settings and samples are
  saved in the DAW's project.

New in 2.2.0 (as Arctic Scream 2.2.0 on the FM-1): **CELL** in Luovos boazu (DEPTH past DARK RUB): the first note is
the anchor, each note after it wakes one more of its sines; EALLU, a new sound for it. Song mode runs every track free (a
shorter pattern is never cut off when the song moves on), chords stay whole when the voices run short, and a VA sound at
a low cutoff no longer carries a DC offset that DRIVE made crumble. With thanks to GR!MM 3.0.

New in 2.1.8 (as Arctic Scream 2.1.8 on the FM-1): **DRIFT** (RETURN, tapped a fourth time: the FM-1's HOME), the mix
moving by itself: the tracks' levels wander slowly, each walks round the stereo field, and a track fading sounds far off.
AMOUNT, PACE, WANDER and DISTANCE; at OFF the mix stays as set. After TheGrizard's After Images.

New in 2.1.7 (as Arctic Scream 2.1.7 on the FM-1): **SUSTAIN**, a sustain pedal's CC 64 from a MIDI keyboard holds the
notes you let go until it comes up; a note played again meanwhile starts afresh.

New in 2.1.6 (as Arctic Scream 2.1.6 on the FM-1): **Luovos boazu** (North Sami: a free reindeer), an eleventh sound
source, a deep calm drone from below (DEPTH, COUPLE, DRIFT, TONE), with SARVVIS, GODDI and LUOVOS; the new MANDALORIA;
**demos that play themselves**: pick one of them, POLAR HOWL or BIEGGA and press PLAY on an empty track; MASTER glides.
Also from 2.1.4 on the FM-1: **ONE-SHOTS** (hold GLO and press a free key), **TIDE** and **GUARD**, and MIDI's
velocity on the keys.

New in 2.1.3: **the stage.** In the Web Player Arctic Scream opens on the polar night, drawn by what plays: four
northern lights, one a track in its colour, hanging as high and bright as it sounds; the selected sound's picture,
torn when it screams; JAHKI's season in the moon; the tracks on the frozen lake; the pads as blocks of ice to click;
snow falling at the tempo. The device is one key away, and the display and the pads still do everything.

New in 2.1.2: two flows. The sound has a thread of its own (the VIBE FM SDK's `VIBE_PARALLEL_AUDIO`): the display, the
northern lights, loading samples and saving run beside it and never break it up, on the VIBE FM's 4 ms buffer.

New in 2.1.1: the automatic save waits for silence (the engine as on the FM-1).

New in 2.1 (as Arctic Scream 2.1 on the FM-1): **Jiekna**, the singing ice, a tenth sound source; **JAHKI** (press
LFO five times: the Arctic's year turning under the music through the eight Sami seasons); **ENV 2** (LOOP, ONSET,
SPREAD, DETUNE); the LFO's **CHAOS**; **MOTION** (hold REC, turn an encoder: the move recorded and looped); **SWELL**
(hold FX, pad 9); JIEHKKI up to 8 hours with START ALWAYS, its dusk, a MOTIF of its own and its notes out over MIDI;
the ice answering and holding its breath; a moving picture for every sound; EVOLVE; SYSTEM 4's SOUND and HELP.

Everything else is as Arctic Scream 2.0: the sound sources (Holvut, Biegga and the rest), 38 factory sounds, JIEHKKI (a
piece that plays itself), RUOHČAT, ŠUOKŊA's pure tunings, DICE, ACCIDENT, GENERATE, the sequencer and the effects. Its
manual: <https://github.com/PolarPatch/Arctic-scream-FM-1/blob/main/MANUAL.md>.

## Play it

- **In the browser:** **[play it in the VIBE FM web player](https://play.thefirmwarehub.com/?fw=arctic-scream-vibe)**.
  Or open the Playground, <https://play.thefirmwarehub.com/>, and drop `arctic-scream-vibe.wasm` from the
  [releases](../../releases) onto the device.
- **In your DAW:** drop `arctic-scream-vibe.zip` onto the VIBE FM VST window (<https://thefirmwarehub.com/convert/#plugdl>).
- **On the VIBE FM:** from The Firmware Hub.

## The controls

| | |
| --- | --- |
| **K1 .. K6** | the demos A1 .. A6 |
| **F1 .. F6** | the pages: SOUND, ENV, LFO, ARP, FX, SEQ (again: the next page; held: its layer on the pads) |
| **SHIFT + F1 .. F6** | SEL, GLOBAL, SAVE; IN (again: SAMPLE), VOICE, ROUTE: sound in, the display split with the tracks |
| **Encoders 1 .. 4** | the four knobs on the display |
| **A** | the track into SPACE (SHIFT: DELAY) |
| **B** | SELECT: the tempo, the sequencer's steps |
| **DATA** | PRESETS: the sounds |
| **Keys** | the selected track (REC: into its sequence) |
| **Pads 1 .. 4** | the track; the selected one again: its LATCH on or off |
| **Pads 5 .. 8** | the projects A .. D (SHIFT + F3 SAVE held: saved there) |
| **Pads 9 .. 16** | DICE: a new part on the track, HUSH, STILL, SWELL, DRIFT, ECHO, PULSE, ARP, MACHINE (PLAY runs it) |
| **PLAY / REC** | the sequencer; REC records it (on SAMPLE: the input into the slot) |
| **STOP** | the sequencer, if it plays; else the track's sound let go (SHIFT: all four) |
| **◀ ▶** | UNDO, REDO |
| **RETURN** | back to HOME |
| **HOME / MENU** | what every control does |

## Build it

You need Zig 0.13.0, Node.js and a shell.

```sh
tools/get_sdk.sh          # the VIBE FM SDK, at the commit this is built with, into sdk/
tools/build.sh            # -> sdk/build/arctic-scream-vibe.{wasm,zip}, then vibe-check
python3 sdk/tools/emulator.py   # play it at http://127.0.0.1:8766
```

The engine in `firmware/arctic-scream-vibe/engine/` is Arctic Scream's, copied unchanged from its repository by
`tools/sync_engine.sh`: fixes go there first. `DEVELOPER.md` has the rest.

## Licence

GPL-3.0-only (`LICENSE`). Who made what, and the licences of the parts (the engine's, the SDK's Apache-2.0 and its
fonts' OFL), are in `LICENSING.md`. "VIBE FM" is a trademark of Sven Trogus; this firmware is built with the VIBE FM SDK.
