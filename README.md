# Neo Hakone 03 — *A Beautiful World*

A single-file, real-time 3D city tour: a fortified caldera metropolis inspired by Tokyo-3, a municipal retraction sequence, a visitor in the sky, a provisional guardian, and a soundtrack that carries the whole five-minute arc. Everything on screen is drawn live in WebGL 2. The soundtrack is a separate local file and is never embedded.

## Artefacts

- `final.html` — the complete interactive work.
- `README.md` — this document.
- `feedback.md` — the independent reviewer's unedited feedback, committed unchanged.
- `draft.html` and `prompt.md` — the earlier draft and the independent review brief, retained in the Git history.

## Requirements

- A current LibreWolf with WebGL 2 enabled.
- `Beautiful World (2021 Remastered).flac` placed in the **same directory** as `final.html`, with exactly that filename. This is the only non-embedded resource.
- A click is required to start the soundtrack because of browser media policies.
- Audio output is enabled and audible. Headphones are recommended.
- A 1920 × 1080 display/window is the intended presentation. The page also adapts to smaller windows.

### LibreWolf note

LibreWolf ships with a per-site WebGL permission gate. If the opening page does not show the city:

1. Open **Settings → LibreWolf → WebGL** and allow WebGL, or
2. open `about:config` and set `librewolf.webgl.prompt` to `false` and `webgl.disabled` to `false`, then reload.

Do not force software rendering or WARP if the machine has a hardware graphics path. The normal LibreWolf graphics path is intended.

## Running it

Open `final.html` directly from the local file system in LibreWolf and click **Enter the city**. No local server is required. If a local server is used, serve the folder containing both `final.html` and the FLAC.

The entire soundtrack plays once from beginning to end. If the browser cannot start the audio, the page shows an **AUDIO SIGNAL LOST** panel with a retry action rather than claiming that sound is live.

## Controls

- **Enter the city** — begin the tour and the full soundtrack.
- **Space** — play / pause.
- **← / →** — seek backwards or forwards by 10 seconds.
- **Click or drag the timeline** — scrub to any point; the visual timeline follows the audio element.
- **M** or **SIGNAL ON / MUTED** — mute / unmute.
- **H** — hide / restore the HUD.
- **F** or **Esc** — enter / leave fullscreen.
- **Click the scene** — play / pause.
- **Return to the gate** on the end card — return to the title screen; click Enter to replay.

## What to look for

- An aerial sunrise over a radial, armoured city.
- A descent down the processional avenue into the black municipal pyramid.
- A monorail passage and a plaza of civic structures.
- **Condition Red**, where the city receives its retraction order. The processional towers and the surrounding wards descend into their shafts; the HUD reports the shift extent.
- A visitor descending through the cloud layer and the city's interception sequence.
- The provisional guardian rising from its silo, framed against the plaza and the visitor.
- A white-light climax, followed by the city's return and the end card.

The chapter names, timestamps and municipal prose in the HUD are synchronized to the played soundtrack time. A live **MEASURED** FPS field and the current render resolution are shown at the top right; the FPS figure is a measured average, not a fixed target.

## Soundtrack and audio handling

The audio is loaded from the exact relative path:

`Beautiful World (2021 Remastered).flac`

It is intentionally **not** embedded, copied, transcoded, tracked in Git, or included in any publication. The local file is supplied externally.

Playback is owned by a normal HTML media element and sent directly to the browser's media output. The main output is deliberately **not** routed through a Web Audio `MediaElementSource`, because that routing can produce silence for local-file playback in some LibreWolf configurations. The visual energy/telemetry is derived from the synchronized timeline and story state, not from live spectral analysis. The play, pause, seek, mute and end states are read from the actual media element.

If the file is absent or playback is rejected, the interface reports a visible audio failure and offers a retry button.

## Visual and technical approach

- Raw WebGL 2; no third-party libraries, CDN scripts, web fonts, image files, or external shaders.
- Procedural instanced city (thousands of towers), tapered tower variants, districts with different facade patterns, civic supertowers, a monorail, moving road traffic, street trees and furniture, a black NERV-style municipal pyramid, defense batteries, a visitor, and a provisional guardian.
- HDR scene buffer with a custom bloom, filmic tone mapping, grain, vignette and a palette that shifts from amber dusk to emergency crimson and back.
- Camera choreography, building retraction, turrets, searchlights, beams, shock rings and large entities are driven by the soundtrack clock rather than an independent animation timer.
- The soundtrack clock is the `<audio>` element's `currentTime`; pausing freezes both the image and the clock.
- A live measured FPS/render-resolution readout is shown in the HUD. If sustained frame rate drops, internal render resolution is reduced automatically, and, after repeated low samples, bloom is disabled as a performance fallback. The composition is targeted at 1920 × 1080 at 60 FPS; actual frame rate depends on the machine's LibreWolf graphics path. The internal canvas is capped at 1920 × 1080.
- The interface is designed for mouse, keyboard and touch-like viewports; at shorter windows the chapter card and transport controls are repositioned so they do not overlap.
- No web requests are made by the page. It is offline after the local files are present.

## External resources disclosure

The only non-embedded resource read by `final.html` is the supplied local file **`Beautiful World (2021 Remastered).flac`**. The browser runtime and system fonts are part of the environment, not project dependencies. There are no remote scripts, stylesheets, fonts, images, analytics, APIs or network services.

## Credits and intent

The city, its districts, civic vocabulary and characters are an original reimagining inspired by the fortress-city imagination of *Neon Genesis Evangelion*. No copyrighted visual assets from that work are used. The supplied recording is presented as the soundtrack and remains the property of its respective rights holders.

Made for local experience in LibreWolf. Not published.
