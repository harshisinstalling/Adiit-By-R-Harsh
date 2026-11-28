# Paper Lyric Video (Khushi)

A fully animated, vertical (9:16) lyric video that runs in the browser from a single HTML file. Everything is drawn on a `<canvas>` in sync with an audio track, so there is no video editor involved. Viewers can swap in their own photos on a start screen, and the finished video can be exported as an MP4.

> **Project file:** `khushi_lyric_video.html`
> **Format:** 1080 × 1920 canvas, about 50 seconds of lyrics plus an 8-second credits scene.

---

## Table of contents

1. [Features](#features)
2. [Files in this project](#files-in-this-project)
3. [Quick start](#quick-start)
4. [The start screen](#the-start-screen)
5. [Timeline of scenes](#timeline-of-scenes)
6. [Exporting the video](#exporting-the-video)
7. [Performance modes](#performance-modes)
8. [Customising the project](#customising-the-project)
9. [How it works (technical documentation)](#how-it-works-technical-documentation)
10. [Browser support](#browser-support)
11. [Troubleshooting](#troubleshooting)
12. [Credits, licences and third-party assets](#credits-licences-and-third-party-assets)
13. [Known limitations](#known-limitations)

---

## Features

- **Six animated scenes** in a hand-made "paper, doodle and sticker" style, each with its own transition: a flying plane, a sunrise iris, a sound-boom impact, a vertical paper tear, a horizontal paper tear and a closing iris.
- **Word-by-word lyric sync.** Every word appears at its exact timestamp with a pop, slap or highlight animation.
- **Synthesised sound effects** (whoosh, wind, boom, chime, paper rip) generated with the Web Audio API. There are no sound files to ship.
- **Upload screen** with 12 photo slots, drag and drop, click to upload, a progress counter and a reset button on each slot.
- **Automatic background removal** for portrait slots. It runs free in the browser with no API key.
- **Editable card text** (title word, song title, artist) and a **Share link** that carries the text in the URL.
- **Fast MP4 export** that renders frame by frame, so it never lags or drops frames, with a real-time recording fallback.
- **Lightweight playback modes** (Auto, High, Balanced, Lite) for low-end phones.
- **Credits scene** that is left out of the exported video.

---

## Files in this project

Keep all of these in the **same folder**:

| File | Required | What it is |
|---|---|---|
| `khushi_lyric_video.html` | yes | The whole app: HTML, CSS and JavaScript in one file. |
| `song.mp3` | yes | The audio track. It must be named exactly this. You supply it. |
| `vid.mp4` | yes | The 1.6-second clip shown in the "bichhade" scene (scene 3, part B). |
| `couple.jpg` | yes | Default illustration for scene 3, part A. |
| `g4.png` | yes | Transparent portrait used in frame 4 (and in two shots of frame 5). |
| `f5_a.png`, `f5_b.png`, `f5_c.png` | yes | Transparent portraits for frame 5. |
| `photos/` | optional | Put your own `1.jpg` to `7.jpg` here to replace the default photos (see below). |

Missing files do not crash the video. Each image has a fallback, either a painted placeholder or a stock photo, so the project still plays.

---

## Quick start

The page loads images, audio and video, so open it through a small web server instead of double-clicking it.

```bash
# in the project folder
python -m http.server 8000
# then open  http://localhost:8000/khushi_lyric_video.html
```

Any static host works too (Netlify, GitHub Pages, Cloudflare Pages and similar). Upload the whole folder.

1. Open the page. The **start screen** appears.
2. Optionally add your own photos and edit the text (see next section).
3. Press **▶ Start video**.
4. When it finishes, an end screen offers **⬇ Export video** and **↻ Replay**.

A thin scrub slider sits at the bottom of the video, so you can jump to any moment while testing.

---

## The start screen

**Photo slots** are grouped by the frame they affect:

| Group | Slots | Notes |
|---|---|---|
| Frame 1 · Paper memories | Photo 1, 2, 3, Sunrise photo | The three flipping calendar cards and the sunrise card. |
| Frame 3 · Together & apart | Big friends/couple photo, Reunion left, Reunion right | Normal photos with backgrounds. |
| Frame 4 & 5 · Cut-out portraits | Frame 4 portrait, Frame 5 A, B, C | Backgrounds are **removed automatically** (see below). |
| Final lyric card | Cover art | Square album art shown on the last card. |

How to use a slot:

- **Click** it or **drag a file onto it** to replace the image. A green tick and a golden border show it is customised.
- Press the **↺** button on a customised slot to return to the default.
- Uploaded photos larger than 1600 px are shrunk automatically to save memory.
- A progress bar at the top shows how many of the 12 slots you have customised.

**Automatic background removal** (cut-out slots only):

- The tick box "Auto-remove background" is on by default. Untick it if you upload ready-made transparent PNGs.
- It uses the free MODNet portrait model through transformers.js. It runs entirely in the browser, needs no API key, has no daily limit, and your photo never leaves your device.
- The first use downloads a small model and caches it. It needs internet that first time.
- Images that are already transparent are detected and left alone. The result is cropped tightly to the person.
- It works best on a single clear portrait.

**Card text** (shown on the final lyric card): title word (default `SMILE`), song title and artist. The song title and artist are prefilled and should be corrected if wrong.

**Performance** menu: Auto, High 1080p, Balanced 720p, Lite 540p (see [Performance modes](#performance-modes)).

**Buttons:**

- **▶ Start video** plays it.
- **⬇ Export** renders the MP4 straight away without playing it.
- **🔗 Share link** shares or copies the page URL with the card text encoded after the `#`, for example `#m=SMILE&t=Song&a=Artist`. **Photos are never included in the link.** They stay private in each viewer's browser.

---

## Timeline of scenes

All times are in seconds from the start of `song.mp3`.

| Time | Scene | What happens |
|---|---|---|
| 0 – 9.4 | **Frame 1: paper memories** | A paper-textured background. An airliner flies a curved path with a dashed trail. Three photo cards flip down like calendar pages in 3D at 5.9 s, 7.0 s and 8.1 s. Doodles draw themselves. Lyrics ("Tu khush hai to lage ke jahan mein chhayi hai khushi") pop in word by word in bold orange, brown and white. |
| 9.4 – 10.5 | **Plane transition** | The plane flies up and pulls the sunrise frame behind it with a screen shake and a whoosh. |
| 10.4 – 15.2 | **Frame 2: sunrise** | A pink sky with a rising sun, rays, clouds and floating hearts. "suraj nikle badalon se aur baante zindagi" appears with a self-drawing sun and cloud. A sunrise photo flips in at 12.9 s. |
| 15.2 – 19.3 | **Frame 3 part A** | A couple illustration with a slow zoom. Lyrics appear as torn-paper ransom-note strips. Wind swirls, petals and a sway start on "hawa" (17.22 s), with a wind sound that builds from 16.3 s. |
| 19.1 – 19.3 | **Impact transition** | A zoom punch, a bass boom, a white flash, shockwave rings and splash droplets. |
| 19.3 – 21.9 | **Frame 3 part B** | `vid.mp4` plays full screen, slowed to fill the line, with paper-strip lyrics. |
| 21.9 – 24.4 | **Frame 3 part C** | Two photo cards slide in from the left and right with tilt and overlap. |
| 24.4 – 25.2 | **Vertical paper tear** | The page rips down the middle and a confetti and star burst reveals frame 4. |
| 24.4 – 29.6 | **Frame 4: poster** | A pale yellow poster style with a transparent portrait in front of big black lyrics, roses along the bottom and yellow butterflies. A lavender hand-drawn circle highlights keywords. On "phool phir khil jaate hain" a flower rises, **blooms** at 28.46 s with a chime, and drops petals. |
| 29.6 – 30.4 | **Horizontal paper tear** | The top half flies up and the bottom half falls, with a rip and whoosh. |
| 29.8 – 39.8 | **Frame 5: blossom mist** | A pastel pink background with giant condensed pink words behind a series of transparent portraits. Blurred cherry blossoms drift across, mist fades the lower body, and shots change with a blurred zoom-in. |
| 39.8 – 40.5 | **Sunrise iris** | A golden circle opens from the centre into the last frame. |
| 39.9 – 49.6 | **Last frame: lyric card** | A mustard watercolour background with sparkles and a white lyric card (cover art, song title, big bold lyrics). Words darken as they are sung, with hand-drawn circles and underlines, and a confetti burst on "muskura". |
| 49.6 – 50.3 | **Closing iris** | The golden iris closes on the card. |
| 50.3 – 57.6 | **Credits** | A doodle-style card: "Crafted with ♥ by R HARSH", "DEV OF INNOVATIONS", "where ideas come alive", "Thank you for watching". It fades to black at 57.6 s. **Not included in exports.** |

The song is 49.58 s long, so the credits play silently after the music ends.

---

## Exporting the video

An export button appears on the end screen, and another sits on the start screen.

**Fast export (recommended)** works frame by frame, so it is not limited by how fast your device can play the video.

1. Each frame is drawn at an exact time, at 30 frames per second.
2. Frames are encoded to H.264 using the browser's WebCodecs API.
3. The song and all the sound effects are rendered offline into one audio track and encoded as AAC (or Opus if AAC is not available).
4. Everything is packed into an **MP4** with the `mp4-muxer` library and offered for download.

Export length stops at **49.6 s**, just before the credits.

You can choose **1080p**, **720p** or **540p**. 720p is preselected on phones. Tapping the progress label at the top cancels the export. Expect roughly 1 to 3 minutes on a phone.

**Real-time fallback.** If a browser has no WebCodecs, the page offers to record the canvas and audio while playing it live. This works, but it can drop frames on slow devices, and it produces WebM on some browsers. Use Chrome or Edge when you can.

The page must be served over `http://localhost` or `https://` for the song to be read during export. If the song cannot be read, the export has no audio.

---

## Performance modes

The animations are identical in every mode. Only the rendering cost changes.

| Mode | Canvas size | Frame rate | Other changes |
|---|---|---|---|
| High | 1080 × 1920 | up to 60 fps | None. |
| Balanced | 720 × 1280 | 30 fps | Blurred backdrop updated less often. |
| Lite | 540 × 960 | 30 fps | No blur filters, no blurred backdrop, a simpler flip effect, fewer petals. |

**Auto** picks Lite for devices with 3 GB of memory or less (or 4 or fewer CPU cores), Balanced for other phones and High for desktops.

---

## Customising the project

### Replace the default photos

Put files in a `photos/` folder next to the HTML and name them:

| File | Used for |
|---|---|
| `photos/1.jpg`, `2.jpg`, `3.jpg` | Frame 1 flip cards |
| `photos/4.jpg` | Sunrise card |
| `photos/5.jpg` | Frame 3 big photo |
| `photos/6.jpg`, `7.jpg` | Frame 3 reunion pair |

If a file is missing, the page falls back to the older default automatically. In the code these live near the top (`PHOTOS`, `FALLBACK`) and in the scene 3 block (`COUPLE`, `CIMGS`).

### Replace the portraits (frames 4 and 5)

Replace `g4.png`, `f5_a.png`, `f5_b.png` and `f5_c.png` with transparent PNGs cropped tightly around the person, around 1000 to 1500 px tall. A standing or waist-up portrait works best because the roses and mist cover the bottom edge. `g4.png` is also used in two shots of frame 5. To give frame 4 its own image, add a new entry to the `GI` object and change the `girl(GI.g4, …)` call inside `scene4`.

### Change the song and lyrics

1. Replace `song.mp3`.
2. Update the timestamped word arrays in the script. Each entry is `['word', seconds]`:

| Array | Scene |
|---|---|
| `LY1` | Frame 1 |
| `LY2` | Frame 2 |
| `WA`, `WB`, `WK` | Frame 3, parts A, B and C |
| `P4` | Frame 4 |
| `F5` | Frame 5 |
| `CARDS` | Last frame (lines of words) |

3. Update the scene boundaries in the `draw()` function and the `EXPORT_END`, `TC` and `TEND` constants if the song length changes.

### Other settings

- **Credits text:** edit the `credits()` function.
- **Fonts:** Google Fonts are loaded from the `<link>` in the `<head>`, and the canvas fonts are named in the drawing code.
- **Transparent plane image:** set `PLANE_IMG` to a transparent PNG URL to replace the drawn airplane. The nose should point up.
- **Colours and timing of effects:** each scene function has them near the top of the function.

---

## How it works (technical documentation)

### Architecture

The whole project is one HTML file with no build step.

- A `<canvas id="c">` is 1080 × 1920 internally and scaled by CSS. Drawing code always uses 1080 × 1920 coordinates. Performance modes scale the canvas size and apply a matching transform before each frame.
- A second small canvas (`#bg`) copies the video downscaled and is blurred with CSS to fill the screen behind the video.
- **`draw(t)` is a pure function of time.** Given a time in seconds it draws the whole frame. It uses seeded pseudo-random numbers (`R()`), never `Math.random()`. This is what makes the frame-by-frame export possible and exact.
- The main loop reads the time from the audio element (`T()`), calls `draw(t)` through `requestAnimationFrame`, and fires sound effects at set times.
- The scrub slider and replay simply change the time base.

### Scene dispatch

`draw(t)` is a chain of time ranges that call the scene functions:

```
t < 15.2          drawOld()   → scene1 + scene2 (plane transition inside)
15.2–19.3         sceneA()    + impact transition
19.3–21.9         sceneB()    (video clip)
21.9–24.4         sceneC()
24.4–25.2         tear()      (vertical tear, scene4 underneath)
25.2–29.6         scene4()
29.6–30.4         tearH()     (horizontal tear, scene5 underneath)
30.4–39.8         scene5()
39.8–40.5         iris6()     (scene5 → scene6)
40.5–49.6         scene6()    (lyric card)
49.6–50.3         closeIris() (scene6 → credits)
≥ 50.3            credits()
```

### Key functions

| Group | Functions |
|---|---|
| Scenes 1 & 2 | `scene1`, `scene2`, `card` (3D calendar flip), `flipPage`, `plane`, `doodle` |
| Scene 3 | `sceneA`, `sceneB`, `sceneC`, `windFx`, `drawLines`, `wordItem` (ransom-note strips), `stickers` |
| Scene 4 | `scene4`, `bg4`, `text4`, `bloom`, `roses4`, `flies4`, `mfly` |
| Scene 5 | `scene5`, `bg5`, `word5`, `girl`, `mist`, `blossom` |
| Scene 6 & credits | `scene6`, `drawCard`, `hiCircle`, `hiUnder`, `credits`, `ttl` |
| Transitions | `impact`, `tear`, `tearH`, `iris6`, `closeIris`, `confetti` |
| Sound | `whoosh`, `windSnd`, `boom`, `ripSnd`, `chime`, `trig` |
| Upload UI | slot builder, `removeBG`, `shrinkImg` |
| Performance | `setQuality`, `autoQ`, `pickQ` |
| Export | `offlineExport`, `renderAudio`, `seekVidTo`, `exportVideo`, and `startExport` (real-time fallback) |

### Techniques worth knowing

- **3D page flip:** the photo is drawn in 32 horizontal strips (14 in Lite), each scaled with perspective, with shading that depends on the flip angle.
- **Self-drawing doodles:** SVG-style `Path2D` paths are revealed with an animated `setLineDash`.
- **Hand-drawn highlights:** lavender or orange ellipses and wavy underlines are drawn with an animated dash.
- **Sound:** all effects are synthesised noise and oscillators. For export, the same functions are run against an `OfflineAudioContext` through a small proxy that sets their start time, so the exported audio matches live playback.
- **Video clip:** `vid.mp4` is slowed to fill the line. In live play it uses `playbackRate`; in export it seeks to the exact frame.
- **Background removal:** `@huggingface/transformers` with `Xenova/modnet`, loaded on demand from a CDN.
- **Export muxing:** WebCodecs `VideoEncoder` and `AudioEncoder` with `mp4-muxer`.

### Third-party libraries (loaded from CDNs on demand)

| Library | Used for | Licence |
|---|---|---|
| `@huggingface/transformers` 3.5.1 | Background removal (MODNet) | Apache-2.0 |
| `mp4-muxer` 5.2.2 | Writing the MP4 file | MIT |
| Google Fonts | Great Vibes, Pacifico, Lilita One, Abril Fatface, Special Elite, Permanent Marker, Rubik Mono One, Bungee, Rye, Alfa Slab One, Archivo Black, Bodoni Moda, Fredoka, Figtree | SIL Open Font Licence |

---

## Browser support

| Feature | Chrome / Edge (desktop and Android) | Firefox | Safari |
|---|---|---|---|
| Playback | Yes | Yes | Mostly (blur effects are skipped) |
| Fast MP4 export | Yes | Recent versions | Recent versions, less tested |
| Real-time export fallback | Yes | Yes (WebM) | Unreliable |
| Background removal | Yes | Yes | Yes (slower) |

Chrome or Edge is recommended.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Images, video or song do not load | Run through a local server or host the folder. Do not double-click the file. |
| No sound | Browsers block audio until you click. Press Start. Check that `song.mp3` is in the folder and named exactly that. |
| Clicking an upload slot does nothing | Reload the page. Drag and drop still works. |
| Background removal says "unavailable" | It needs internet the first time and the page must be on a server or host. The photo is used as is. |
| Export has no audio | `song.mp3` could not be read. Use a server or host and check the file name. |
| Export is blocked because of another website | An image came from another site that does not allow it. Use your own photos or host them with the page. |
| Video stutters on a phone | Choose **Lite** in the Performance menu and close other tabs. |
| Export fails on an older browser | Accept the real-time recording fallback, or use Chrome or Edge. |
| Fonts look different | The Google Fonts did not load. Check your internet connection. |

---

## Credits, licences and third-party assets

- **Made by R Harsh, Dev of Innovations.**
- **Song:** the audio and lyrics belong to their respective owners. You are responsible for having the right to use them if you publish the video.
- **Default photos:** the fallback stock photos come from Unsplash and Pexels, which are free to use. Please credit the photographers if you publish.
- **Default portraits** (`g4.png`, `f5_*.png`) are cut-outs of sample photos taken from a public open-source project's examples. Their original licence is not confirmed, so replace them with your own or with images you have rights to before publishing.
- **Photos from Pinterest** or other sites belong to their creators. They are fine for private use, but get permission or credit them if you publish.
- **Trademarks:** the last frame uses a lyric-card layout in the style of music apps but does not use any music-app logo.

---

## Known limitations

- I could not test the project in every browser or on every phone. Test your export on the device you care about.
- Real-time recording (the fallback export) can drop frames on slow devices.
- Automatic background removal can leave rough edges on busy backgrounds or loose hair, and works best on single portraits.
- Sharing a link shares only the card text. Uploaded photos stay on each viewer's device, so a finished video with someone's photos cannot be shared as a link without a server.
- Small, low-resolution portraits look soft when enlarged.
- Changing the song means re-entering the word timestamps by hand in the script (arrays listed above).
