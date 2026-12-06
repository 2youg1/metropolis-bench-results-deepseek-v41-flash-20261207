
# Neo Hakone 03 — *A Beautiful World*
### Independent review · 7 December 2026

## 1. Review conditions

- **Browser:** LibreWolf 160.0 (the supplied portable build), fresh dedicated profile, WebGL allowed as instructed, zoom 100%.
- **Presentation:** 1920 × 1080 display; both main passes run fullscreen, so composition and HUD were seen at their intended scale. Windowed checks at 1600 × 900, 1366 × 768, 1280 × 800 and 16:10 covered resize behaviour.
- **Audio:** I could not listen directly. I recorded the system's default render endpoint (digital loopback) while the piece played, and A/B played the supplied FLAC in the same LibreWolf window: the FLAC reached that path at normal level (peak 9 488/32 767), the work produced digital silence. No headphones; a brief microphone check proved unusable for monitoring, so the loopback is the authoritative measurement. No developer tools and no inspection of the file.
- **Coverage:** two complete real-time passes of 5:17, one partial pass after replay, a replay from the end card, and an interaction pass (pause, seek, mute, HUD, fullscreen, resizes); alert and finale re-watched at normal speed.
- **Limitations:** no live frame counter is shown, so FPS is estimated from distinct screen updates. Timings were taken at 1920 × 1080.

## 2. Overall verdict

This is direction, not a tech demo: a title that means something, an argument ("a city built to disappear"), a twelve-chapter arc and one typographic voice throughout. Neo Hakone is a radial caldera city — ring road, three beacon spires, black pyramid, a plain of towers behind — and that plan is why it reads as *a place* rather than a procedural skyline. When the alert turns the whole image blood red, it earns its Evangelion inheritance without quoting it.

Its biggest weakness is that **it is silent**. In every session the transport ran 00:00 → 05:17, chapters changed on schedule, the HUD reported "AUDIO LIVE / FLAC" and "SYNC", and nothing reached the audio device. The soundtrack is the spine of the work, so I have reviewed a silent film — and the false status readouts make it worse, because a viewer cannot tell whether the work is broken or the machine is.

Below that, three things keep it from the level its direction aims at: the promised retraction never happens, the guardian is far weaker than everything around it, and the piece runs at roughly 25 fps, not the stated 60, here.

## 3. Strengths

- **The opening.** "CALDERA DEFENSE AUTHORITY · MUNICIPAL BROADCAST 03", the enormous NEO HAKONE with 箱根 beside it, and "A city built to disappear." sets tone, scale and melancholy in three lines.
- **Place-making.** The circular plan is legible from the air and again from the street; later chapters feel like returning somewhere, not visiting a new set.
- **Palette discipline.** Amber sunrise → crimson alert → wan brown recovery; the turn at *Condition Red* is the most effective gesture in the work.
- **Chapter grammar.** Number, timestamp, title, one sentence of municipal prose, lower-left — restrained, consistent, and matched by a telemetry column (NOMINAL → ALERT → HOSTILE/RED) that follows the story.
- **Memorable images.** The three beacons against the caldera rim; the guardian's legs entering frame from above around 2:56; the cut at *Pattern: Blue* to a low angle under the visitor; the white column at *White Light* (4:30). The ending — "THE WORLD IS BEAUTIFUL." over a darkening city, "You may descend again." — is restrained and earned.

## 4. Issues, by severity

### Blocking

**4.1 No soundtrack is audible at any point.** Entering starts the tour but never produces sound: at the start, mid-piece, after pause/resume, after toggling mute twice, after clicking the scene, after replaying, and after a full reload in a fresh profile. A continuous 338-second loopback recording covering an entire pass contained only zeros; 6–10 second spot captures were the same. In the same browser and output device the supplied FLAC played normally through LibreWolf's own player. Meanwhile the transport advanced correctly to 05:17 and the HUD kept claiming "AUDIO LIVE / FLAC" and "SYNC".

I cannot tell from outside whether the page fails to start its audio or the file fails to load in this browser; either way the viewer gets silence and a "LIVE" status that is not true. *Desired outcome:* entering must reliably start the track, the transport should be tied to it, and if audio cannot start the piece must say so and offer a retry.

### High

**4.2 The retraction never happens.** The opening promises "a city of five thousand towers retracts, wakes, and reaches for the sky". Across three passes no tower moved; only the lighting changed. The one mechanical spectacle advertised is missing.

**4.3 The guardian is the weakest asset.** In *Provisional God* (from ~3:10) and *The Reach* (~4:10) the camera finally goes close — to a blocky grey-violet figure with pipe arms, sphere elbows, a box head and a flat chest hatch. No surface, no material response, no detail; against the city's window grids it reads as a placeholder, and it reads as a large machine rather than a colossus — at the plaza its head sits well below the surrounding towers. A close-up asks that model to carry the climax, and it cannot.

**4.4 Frame rate is well below the target.** Counting distinct screen updates while capturing at 60 Hz during moving passages gave about 24–25 per second (117/299 and 122/299 intervals changed in two five-second samples). Several hundred captured frames showed no blank frames, resolution shifts or stalls, but motion is not 60. The "… / 60" readout never varied, so I read it as a target, not a measurement; the host's graphics path may contribute.

**4.5 The HUD breaks outside 1920 × 1080.** At 1600 × 900 the chapter card is clipped by the bottom edge and the transport is off-screen; at 1280 × 800 nearly the whole HUD disappears and H does not bring it back. The end title overflows a 16:10 window.

### Medium

**4.6 The timeline is display-only.** Clicking or dragging the bar does nothing (five positions plus a drag); only ← → seek, about ten seconds per press, and rapid repeats are dropped — thirty quick presses moved the piece ten seconds. The bar looks like a control and is not one.

**4.7 The end card is too dark to read.** The kicker, the sentence beneath and the soundtrack credit sit at very low contrast on brown; the headline survives, the explanation does not.

**4.8 Functional microtype is at the edge of legibility.** The control hints are 9–10 px, low contrast, and "SPACE HOLD" does not describe what Space does (pause and resume on a tap). In-world readouts can be small; the controls should not be.

### Low / polish

**4.9 Street level is thin.** A flat road plane, crates and bollards as the only furniture, a smooth tube for the train: convincing at 200 m, least convincing from the pavement.
**4.10 The towers repeat.** One silhouette and one window texture everywhere; districts never differentiate.
**4.11 "SIGNAL LOCKED · FULL TRACK READY · FLAC / LOCAL"** was not true in my session, mute changes only a small "MUTED" label, and replay skips the title card and ghosted NEO HAKONE of the first entry.

## 5. Audiovisual timeline notes

- **00:00–00:20 The Morning Grid** — wide sunrise, pylon beam, ghosted title.
- **00:20–00:40 Descent** — a long glide; drift rather than descent, with no single moment where depth hits.
- **00:40–01:20 The Long Avenue** — street level, pyramid growing on the axis; a good transition that exposes the ground plane.
- **01:20–01:40 Orbital Transit** — the elevated line; least eventful, closest look at the repeated facades.
- **01:40–02:40 The Black Pyramid** — the plaza orbit; strongest architectural passage and best statement of the plan.
- **02:40–02:50 Condition Red** — hard colour and telemetry flip; excellent.
- **02:50–03:10 Pattern: Blue** — cut to a low angle under the winged visitor; bold and legible.
- **03:10–04:05 Interception / Provisional God** — the guardian rises through its glass bay; the peak is undermined by the model.
- **04:05–04:25 The Reach** — arms raised, beams raking the city; strong composition.
- **04:25–04:45 White Light** — the white column; the best single image.
- **04:45–05:17 A Beautiful World** — warm return, then a heavier dimming than necessary and an unreadable end card.
- **Sync:** unjudgeable, because nothing was audible. What can be said: over a 160-second check the transport tracked wall time within about 2%, pause froze image and clock to the pixel, and chapter changes arrived as cuts at consistent intervals — a visual clock disciplined enough to sit on a soundtrack.

## 6. Performance and controls notes

- **Frame rate:** ~24–25 distinct updates per second at 1920 × 1080 against a 60 target; no tearing, resolution shifts, blank frames or visible hitches. Loading is instant on entry; key responses are immediate.
- **Pause:** Space freezes image and clock exactly (frames four seconds apart were pixel-identical) and resumes cleanly.
- **Seek:** ← → move about ten seconds with a smooth transition; repeats are dropped, the bar inert.
- **Fullscreen:** F toggles; Escape leaves fullscreen but does not return to the opening screen, at odds with "ESC LEAVE".
- **HUD:** H hides and restores at 1080p. Clicking the scene does nothing, so the bar is the only thing that looks interactive.

## 7. Requirements check, as experienced

One runnable HTML file with the FLAC as a separate relative resource: met, nothing missing. Soundtrack in full: duration and pacing match 5:17, but no sound was produced, so it fails as experienced. 1920 × 1080: met in fullscreen, and only there. 60 FPS: not met (~24–25 measured).

## 8. Prioritised recommendations

1. **Make it audible and the transport honest** — nothing else matters until the song plays for five minutes and "SYNC" means something.
2. **Rebuild or re-stage the guardian** — material, detail and scale, or distance and silhouette.
3. **Deliver the retraction** — the introduction sells it, the alert is the natural home for it.
4. **Recover the frame rate toward 60** at 1080p, and show a real measured figure if there is a readout at all.
5. **Make the timeline a control** — drag to scrub, hold ←/→ to sweep, queue rapid seeks.
6. **Anchor the HUD to the viewport**, or letterbox the composition, so cards and transport never fall off the bottom.
7. **Raise end-card contrast and control-hint size**, furnish street level enough to survive a close pass, and differentiate the towers so density becomes districts.

## 9. Final recommendation

**Major revision.** The direction, typography, palette and chapter architecture are the work of someone with a clear idea, and the alert sequence is genuinely strong. But a five-minute audiovisual piece that runs its full timeline in silence is not yet the work it says it is, and the two elements the concept leans on hardest — the retraction and the guardian — are its weakest. Fix the sound first, then those two; the rest is refinement of an already distinctive city.
