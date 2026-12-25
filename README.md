# Parts & Service: After Hours

A first-person 3D horror room in a single HTML file, built with Three.js. Walk around a dim "Parts & Service" room, watch it through a security camera, and see what happens when the power cuts out.

This is an unofficial fan project inspired by *Five Nights at Freddy's*. It isn't affiliated with or endorsed by the game's creator or publishers.

## Features

- **Animatronics:** Withered Bonnie, Freddy, Foxy and Chica, with head twitches and glowing eyes. In some blackouts, one or two turn their heads to follow you.
- **Power cycle:** a swinging bulb that flickers and, every 60–120 seconds, dies for 20 seconds.
- **Cupcake:** it can move around in the dark and use the air vent.
- **Golden Freddy:** a rare visitor during a blackout.
- **CCTV:** a sweeping security camera you can look through.
- **Atmosphere:** sparking wires, electrical and vent sounds, a camera motor, weathered posters, a guitar, gift boxes and a floor reflection.

## Getting started

1. Download the HTML file.
2. Open it in a current desktop browser with WebGL, such as Chrome, Edge or Firefox.
3. Click or press a key to turn on sound.

You need an internet connection, because Three.js r128 and its GLTFLoader load from public CDNs. The file is about 36 MB, so give it a few seconds to load.

## Controls

| Input | Action |
|---|---|
| `W` `A` `S` `D` or arrow keys | Move |
| Mouse | Look (click to lock, `Esc` to free) |
| `C` | Toggle CCTV view |
| `V` | Switch between child and adult eye height |
| `R` | Reset to the default view |
| `B` | Start a blackout |
| `Shift` + `B` | Start a blackout and prompt the cupcake to move |
| `G` | Trigger the Golden Freddy visit |

**Touch screens:** use the on-screen arrows and the `R`, `C` and `B` buttons. You can also drag up or down to walk, drag left or right to turn, and drag with two fingers to look around. Tap to change eye height.

## The Golden Freddy sequence

It happens in about 1 of every 12 blackouts.

| Time | What happens |
|---|---|
| 0–2 s | Total darkness |
| 2–7 s | Two white dots glow |
| 7–15 s | The light flickers and Golden Freddy sits alone, twitching |
| 15–17 s | Total darkness |
| 17–20 s | Sparks and the others return, still in blackout |
| 20 s | Power is restored |

## Customising

Edit these values in the HTML file:

| What | Where |
|---|---|
| How often Golden Freddy appears | `GOLD_CHANCE` (`0.08` by default) |
| Time between blackouts | `const gap=()=>60+Math.random()*60` (seconds) |
| Size of Foxy and Chica | the `2.3` in their `standing(...)` calls |

## Troubleshooting

- **Blank screen:** check your internet connection and that WebGL is enabled.
- **No sound:** click or press a key, and check that the tab isn't muted.
- **A character is missing:** wait a few seconds. If loading fails, a message may appear at the bottom.
- **Mouse won't lock:** some embedded previews block it. Open the file directly, or hold the mouse button and drag.

## Credits

| Asset | Creator (Sketchfab) | Licence |
|---|---|---|
| Withered Freddy | juztandy | CC BY-NC-ND 4.0 |
| Withered Foxy | juztandy | CC BY-NC-ND 4.0 |
| Withered Chica FNaF VR HW | Captain Allen | CC BY 4.0 |
| FNaF HW Cupcake | Captain Allen | CC BY 4.0 |
| FNaF 2 Withered Golden Freddy | ShadowTan | CC BY 4.0 |
| Withered Bonnie | *add creator* | *add licence* |

Some models have been posed, or had their textures resized or re-saved.

Also credit the sources of the poster images and recorded sounds here.

## Sharing and licensing

- The CC BY-NC-ND models can't be used commercially, and modified versions of them may not be shared. Check this before publishing the file or uploading it to a public repository.
- *Five Nights at Freddy's* characters and artwork belong to their respective owners. A model's Creative Commons licence doesn't grant rights to the underlying characters.