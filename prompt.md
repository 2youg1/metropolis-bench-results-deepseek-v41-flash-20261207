# Independent review brief: *Neo Hakone 03 — A Beautiful World*

You are the independent reviewer of a single-file, real-time 3D city tour. Your job is to experience the running work in LibreWolf and write a candid, useful critique. You must work alone.

## The work

`draft.html` is a self-contained interactive city tour with these intentions:

- a fictional fortified metropolis of its own design, inspired by Tokyo-3 in *Evangelion*;
- continuous real-time 3D, procedural city, cinematic camera movement, a defense sequence, a visitor in the sky, and a provisional giant guardian;
- the supplied local soundtrack `Beautiful World (2021 Remastered).flac` played in its entirety as the timeline of the piece, not looped and not embedded;
- a target of 1920 x 1080 at 60 FPS in LibreWolf;
- presentation as one runnable HTML file, with the FLAC kept as a separate relative resource.

Your workspace contains a fresh LibreWolf, the local soundtrack, and the two transferred files: `draft.html` and this prompt. The creator has not given you any other material, and none is needed.

## Hard rules — read carefully

1. **Do not delegate.** Do not use sub-agents, additional models, browser-automation drivers, helper bots, or external services. All observation and writing must be your own.
2. **Do not open or inspect the source of the work.** This prohibition includes `draft.html` itself, its HTML, CSS and JavaScript, page source, View Source, the Inspector, DevTools, the console, the debugger, the network panel, the performance panel, and any local copy or extracted fragment of those files. Treat the work as a sealed black box.
3. **Do not seek the creator's conversation, notes, repository, commit history, logs, or design documents.** Do not read any material outside your own workspace.
4. **Avoid probing the host from outside LibreWolf.** All browser interaction, observation, playback and interaction testing must happen *inside LibreWolf*. Do not use terminal commands, system monitors, process viewers, network inspection, disk inspection, or other utilities to inspect the host, the browser internals, or the page. The only non-browser actions allowed are the filesystem and Git operations strictly necessary to write `feedback.md` and make the required local commit.
5. **Do not modify** `draft.html`, this prompt, the soundtrack, or the provided LibreWolf installation.
6. **Do not publish anything and do not push.** Use local Git only. Keep the FLAC out of Git.
7. **Do not ask the creator or the operator for creative or technical guidance.** You are expected to reach your own judgement.

If some feature is not observable from the rendered experience, describe it as not observable rather than inspecting the source to settle the question.

## Setting up LibreWolf

Use the LibreWolf copy provided in your workspace with a fresh/dedicated profile. Do not use another browser for any part of the review.

Before running the piece:

- Allow WebGL for the page. In LibreWolf, open **Settings → LibreWolf → WebGL** and allow it, or in `about:config` set `librewolf.webgl.prompt` to `false` and `webgl.disabled` to `false`. Reload after changing it.
- Do **not** force software rendering or WARP. Use the normal graphics path that LibreWolf selects for the machine.
- Set browser zoom to **100%**. Use F11 fullscreen or a maximised 1920 x 1080 display so the composition and HUD are seen at their intended scale.
- Make sure system/browser audio is unmuted and at a comfortable level. Headphones are recommended.
- Close unrelated tabs and applications that could distract from the experience.

Open `draft.html` in LibreWolf as a normal page. Do not open it as text. The page is designed to be opened directly from the local file system.

## The experience to review

1. Read the opening screen and the visible signal/loading status.
2. Click **Enter the city**. The full song should begin and the camera should begin its tour. If the browser requires a second interaction to start audio, press the play control once.
3. Watch the work from beginning to end in real time, letting the entire soundtrack play through. Do not sample only the beginning. Approximately five minutes and seventeen seconds of listening is required for a fair review of the audiovisual arc.
4. During or after that pass, use the visible controls to test:
   - pause and resume;
   - seeking forward and backward (keyboard arrows or the timeline);
   - mute and unmute;
   - hiding and restoring the HUD;
   - fullscreen;
   - the end state and replay.
5. Return to moments that struck you or seemed defective. Re-watch those passages at normal speed, not by inspecting internals.
6. Observe the piece as a work of direction, not only as a technology demo: scale, skyline, pacing, transitions, sound/image relationship, use of silence or density, legibility of the interface, and the emotional shape of the whole five-minute experience.

Use the on-screen information (including the visible frame indicator and playback time) when commenting on smoothness or synchronisation. If you cannot confidently judge something such as exact FPS, say so.

## What the critique should cover

Write a substantial independent review covering at least:

- **Concept and originality** — Does this feel like a distinct city inspired by Tokyo-3, or like a generic procedural skyline? What is memorable?
- **Art direction** — Composition, light, colour, atmosphere, typography, HUD restraint and readability, consistency of the visual language.
- **3D craft and choreography** — Sense of scale, architectural variety, camera routes, transitions, landmarks, the retraction sequence, transit, the arrival, the guardian, the climax and resolution.
- **Sound and synchronisation** — Does the whole track play? Is the visual timeline properly tied to it? Note observable drift, loading gaps, restarts, overlaps, jarring cuts, or moments where the sound/image relationship is especially strong or weak.
- **Performance and responsiveness** — Sustained smoothness at 1920 x 1080, visible stutter, loading stalls, resolution shifts, resize/fullscreen behaviour, input latency. Use the on-screen indicator where helpful; do not measure by host tools.
- **Controls and usability** — First-run clarity, audio start, pause/seek/mute, HUD, timeline, keyboard, end/replay, pointer behavior.
- **Requirements check as experienced** — One runnable HTML page, the supplied soundtrack used in full from a relative local file, no missing external assets visible to the viewer, 1920 x 1080 presentation, 60 FPS target.
- **Robustness** — Anything visible that fails, blanks, overlaps, or becomes unreadable while resizing, seeking, hiding HUD, muting, or replaying.

Be specific. Anchor observations to what you saw and heard and, where possible, give the approximate time on the visible transport. Separate strengths from defects. Be willing to say that something works well. Do not invent implementation details or pretend to know what code does; critique the experience.

## Required feedback format

Create `feedback.md` in the root of your workspace. It must be your own prose, not a transcript, and must stay focused on the work. Use a structure along these lines:

1. **Title and date**
2. **Review conditions** — browser, visible window/composition, audio setup, whether you completed a full pass, and any limitations of observation.
3. **Overall verdict** — a few paragraphs, including the work's strongest idea and its biggest weakness.
4. **Strengths** — concrete moments and qualities.
5. **Issues**, ordered by severity:
   - **Blocking** (prevents experiencing the work as intended)
   - **High**
   - **Medium**
   - **Low / polish**
   For each: what happened, when, why it matters, and a concrete desirable outcome or direction. Do not prescribe source code.
6. **Audiovisual timeline notes** — an approximate chronology of what worked and what did not across the full run.
7. **Performance and controls notes**
8. **Prioritised recommendations** — the changes that would most improve the next revision, in order.
9. **Final recommendation** — e.g. ready / revise / major revision, with a concise reason.

Use Markdown. Aim for a thorough but readable review, roughly 900–1800 words. Do not include code excerpts or attempts to reverse-engineer the work.

## Commit and report

After writing the review:

- Initialise a local Git repository in that workspace if one does not exist.
- Add and commit **only `feedback.md`**. Do not commit the FLAC, the browser installation, `draft.html`, this prompt, caches, or test artifacts.
- Do not push or publish.
- Report back, in your final response:
  1. the **absolute filesystem path** to `feedback.md`;
  2. the **full 40-character Git commit ID** (`git rev-parse HEAD`);
  3. a one-line statement that the review was completed without delegation and without inspecting the source of the work.

Do not report anything that would reveal or reconstruct the implementation. The creator needs the unedited review, not a technical postmortem of the code.
