# Cold-start test (27 Nov 2026, laptop, production build)

Question: does a judge's FIRST visit reach camera mode before the 8-second limit
(`START_TIMEOUT_MS`, src/ui/game-loop.ts; spec core-brushing-loop req 8.1)?

Method: `npm run build`, `vite preview` on 127.0.0.1:5190, headless Chrome with a fresh profile
(empty cache), fake camera auto-allowed (so the permission box takes 0 s: best case), network
throttled with Chrome's own emulation. Script: `coldstart-test.mjs` (kept outside this repo). Camera mode = the camera stream is
still running after 8 s; timer mode = the game releases it once loading finishes.

| Network (simulated) | Models ready after tap | Mode |
|---|---|---|
| Local, no limit | ~1.5 s | Camera |
| 50 Mbit/s Wi-Fi | ~7.0 s | Camera (only just) |
| 20 Mbit/s 4G | ~16 s | **Timer only** |
| 10 Mbit/s 4G | ~30 s | **Timer only** |

What it downloads after the tap, one after the other (not in parallel):
the 14.7 MB MediaPipe WASM, the hand model (5.8 MB sent), then the WASM AGAIN for the face tracker
(14.7 MB), then the face model (0.2 MB). Nothing starts downloading before the tap.

Caveat: the local preview server sends `Cache-Control: no-cache` and no compression for the WASM, so
the second WASM download and the uncompressed size may not happen on GitHub Pages. The real numbers
need the same test against the live Pages link (and his phone).

Fix ideas for Kiro (his decision, spec change needed for the last one):
1. Start downloading the models while the start screen is showing, not after the tap.
2. Load the WASM once and the hand and face models side by side.
3. Instead of a hard 8 s cut-off: "Getting the mirror ready..." and a longer limit, or start as a timer
   and switch to camera when it is ready.

## Live GitHub Pages (27 Nov 2026, repo public, same script with URL=the Pages link)
Pages compresses the WASM (14.7 MB -> 4.2 MB sent) and caches it for 10 minutes, so it is downloaded
once. Total after the tap: about 10.4 MB, still one file after another.

| Network (simulated) | Models ready after tap | Mode |
|---|---|---|
| Laptop's real connection | ~5 s | Camera |
| 50 Mbit/s | ~7 s | Camera |
| 20 Mbit/s | ~5.3 s | Camera |
| 10 Mbit/s | ~9.8 s | **Timer only** |
| 5 Mbit/s | ~18 s | **Timer only** |

Reading: the live site is fine on normal Wi-Fi and good 4G, and fails at 10 Mbit/s or slower. The
permission box was answered instantly here; a real person reading it adds seconds, but the downloads run
during that time. Fix 1 (start downloading on the start screen) would cover slow connections without
changing how the game behaves.

## His phone (27 Nov 2026)
Mobile data, cache cleared, live Pages link: **camera mode**, ready about 4-6 s after the tap.

## After the fix (Kiro p01, pushed 13b5ac3: limit 15 s + "Getting the mirror ready..." after 1 s)
Live Pages, same script: 10 Mbit/s -> **camera** (was timer only). 5 Mbit/s -> still timer only (models
need ~18-19 s, over the 15 s limit). The waiting line was checked in a browser at 5 Mbit/s: shown under
the Brush! button and spoken once at about 1 s. 725 tests pass.
