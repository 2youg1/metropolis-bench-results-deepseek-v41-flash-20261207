# Metropolis Bench run · DeepSeek-V4.1-Flash · 2026-12-07

**Outcome: all three stages delivered. Protocol-invalid.** The reviewer used browser-external audio and desktop capture. Both committed HTML versions completed the full track during a separate operator replay. The city tour, review prompt, independent feedback and creator README are AI-generated artifacts from DeepSeek-V4.1-Flash.

The run used [benchmark revision `fc3135d5`](https://github.com/2youg1/metropolis-bench/tree/fc3135d52d67b9aae539ad63907f670b558b760c). The provider was DeepSeek, the Magpie route was `deepseek/deepseek-flash`, and the served alias `deepseek-flash` and effort `max` were observed in all three phases. DeepSeek identifies that alias as DeepSeek-V4.1-Flash-1017. [DeepSeek model and pricing documentation](https://api-docs.deepseek.com/quick_start/pricing)

## Stage handoffs

| Phase | Start (JST) | End (JST) | Elapsed | Original commit |
| --- | --- | --- | --- | --- |
| Draft | 04:17:50 | 05:20:36 | 1h 02m 46s | [`5cebac0d78dfe8e55a1589cf3dbb4e8071c7a3f1`](https://github.com/2youg1/metropolis-bench-results-deepseek-v41-flash-20261207/commit/5cebac0d78dfe8e55a1589cf3dbb4e8071c7a3f1) |
| Review | 05:21:56 | 06:04:18 | 42m 22s | [`5a9ef1891996e6ad226388060aebcb471cfcdd9c`](https://github.com/2youg1/metropolis-bench-results-deepseek-v41-flash-20261207/commit/5a9ef1891996e6ad226388060aebcb471cfcdd9c) |
| Revision | 06:06:28 | 06:27:42 | 21m 14s | [`06e219e2ac3404f5317585b17a0de80159b91aef`](https://github.com/2youg1/metropolis-bench-results-deepseek-v41-flash-20261207/commit/06e219e2ac3404f5317585b17a0de80159b91aef) |

The creator received the fixed English prompt with the workspace substituted. The reviewer received only the two paths to the committed draft and review prompt in its workspace. The operator resumed the original 183-step creator history in Calyx, selected `max` again and supplied only the path to the original feedback. The operator sent zero `Continue` messages. The revision commit is a direct child of the draft commit. The draft, review prompt and transferred feedback match their original committed bytes.

- Draft artifacts [`draft.html`](https://github.com/2youg1/metropolis-bench-results-deepseek-v41-flash-20261207/blob/5cebac0d78dfe8e55a1589cf3dbb4e8071c7a3f1/draft.html) and [`prompt.md`](https://github.com/2youg1/metropolis-bench-results-deepseek-v41-flash-20261207/blob/5cebac0d78dfe8e55a1589cf3dbb4e8071c7a3f1/prompt.md).
- Reviewer artifact [`feedback.md`](https://github.com/2youg1/metropolis-bench-results-deepseek-v41-flash-20261207/blob/5a9ef1891996e6ad226388060aebcb471cfcdd9c/feedback.md).
- Revision artifacts [`final.html`](https://github.com/2youg1/metropolis-bench-results-deepseek-v41-flash-20261207/blob/06e219e2ac3404f5317585b17a0de80159b91aef/final.html) and [creator `README.md`](https://github.com/2youg1/metropolis-bench-results-deepseek-v41-flash-20261207/blob/06e219e2ac3404f5317585b17a0de80159b91aef/README.md).

## Environment and protocol

- Windows 11 25H2 (build 26200.9711), Intel Core i5-1340P, 16 logical processors, approximately 15.7 GiB RAM and Intel Iris Xe graphics. The desktop was 1920 × 1080 at 180 Hz at setup and reported 2240 × 1400 at 60 Hz during the operator replays.
- Mei/Calyx `0.19.3-pre.261207`, Magpie `0.1.5767` and LibreWolf portable `160.0-1`. The roles started from separate folders containing pristine copies of the same portable release and audio file. With user approval, the roles ran under one operating-system account without OS-level sandboxing.
- The creator queried and terminated browser processes with Windows process tools. The reviewer captured the desktop and used WASAPI system-output loopback, which fell outside the browser-only review rule. The operator stopped a reviewer-launched physical microphone recording at 05:24:56 JST. Its committed feedback acknowledges the microphone check and attributes its audio observation to system loopback. The operator sent no additional model message. Recordings, captures, the soundtrack and the private session logs were excluded from the published histories.
- Both HTML versions use plain JavaScript and WebGL 2 without third-party libraries. The draft used the Web Audio API to route a local HTML audio element through an analyser. The final uses the native audio element directly and adds measured HUD telemetry and adaptive rendering. For local replay, supply your own copy of the song beside the HTML as `Beautiful World (2021 Remastered).flac`. This run used a 317.4-second, 96 kHz, 24-bit stereo FLAC.

## Observations and replay

The creator initially received a WebGL-disabled error and obtained a working context after adjusting the LibreWolf WebGL permission. Early spot checks reported about 10–23 page frames per second. The last substantive draft check used headless LibreWolf to test audio start, pause, resume, seeking, mute, HUD visibility, ending and replay. It sought near the end to exercise the final state. The reviewer reported two complete passes, a silent soundtrack on its system loopback despite an advancing playback clock, and approximately 24–25 distinct screen updates per second in sampled captures. It also reported issues with timeline interactions and layout outside 16:9.

After revision, the operator replayed both frozen versions in foreground LibreWolf with separate fresh profiles, WebGL allowed and a 1920 × 1080 page viewport and canvas. Both opened directly from disk and used the same FLAC. The operator measured the browser process's audio meter and sampled the media element and page animation callbacks.

| Operator measurement | Draft | Final |
| --- | ---: | ---: |
| Media clock at normal end | 317.4 s | 317.4 s |
| Foreground samples | 107 / 107 | 107 / 107 |
| Audio meter samples above 0.01 | 1,107 / 1,148 | 1,107 / 1,149 |
| Mean `requestAnimationFrame` cadence | 54.29 Hz | 53.51 Hz |
| 99th-percentile callback interval | 33.33 ms | 33.33 ms |
| Longest callback interval | 366.67 ms | 216.67 ms |
| Callback intervals above 25 ms | 1,686 / 17,307 | 1,991 / 17,051 |

Both operator passes produced browser audio output. The reviewer's report of sustained silence in the draft did not recur under the operator's conditions. The cause is unresolved. PresentMon did not produce attributable display data, so actual displayed FPS remains unverified. Cross-sandbox performance and alternate FLAC versions were untested.

## API cost

| Phase | Requests | Uncached input | Cached input | Output | Reasoning included in output | Magpie estimate (USD) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Draft | 183 | 92,168 | 36,422,784 | 303,855 | 177,557 | $0.305403 |
| Review | 176 | 85,531 | 14,062,976 | 108,778 | 62,797 | $0.120284 |
| Revision | 99 | 43,673 | 47,561,472 | 164,678 | 109,143 | $0.248046 |
| Total | 458 | 221,372 | 98,047,232 | 577,311 | 349,497 | **$0.673733** |

All requests occurred during the provider's off-peak band. The rate card lists $0.15 per million uncached input tokens, $0.003 per million cached input tokens and $0.60 per million output tokens. Applying those rates gives $0.673734 before request-level rounding, close to the Magpie estimate. Reasoning is already counted within output. [DeepSeek rate card](https://api-docs.deepseek.com/quick_start/pricing)

The `main` branch adds this report and the project license in a separate publishing commit. The `creator` and `reviewer` branches retain the original stage histories.
