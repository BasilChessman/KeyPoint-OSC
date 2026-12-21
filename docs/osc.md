# OSC reference

Actions are accepted under `/keypoint/...` (used by the KeyPoint OSC Companion module) and `/oscpoint/...` (OSCPoint-compatible clients such as the Zinc: OSCPoint module). The paths after the prefix are the same; this page writes them without the prefix. Actions arrive on UDP port **35551**.

Feedback routing:
- A client that sends `/keypoint/...` messages is answered in KeyPoint format, from port 35551 to the address and port it sent from. It's forgotten after 15 s of silence; the Companion module pings every 3 s.
- The **Feedback to** host and port (default 127.0.0.1:35550), and "the last controller" for `/oscpoint` senders, get the format chosen under **Feedback format** (KeyPoint by default).

Both formats can be in use at the same time.

Text arguments can be an OSC string (ASCII) or a blob holding UTF-8. Numbers can be int or float. Bundles are accepted, and their messages run in order.

Legend: ✅ supported · ⚠️ supported with a caveat · ❌ not supported (ignored and logged)

## Actions

| Address | PowerPoint | Keynote |
|---|---|---|
| `next`, `previous` | ✅ steps builds; works in the background | ⚠️ Keynote is brought to the front if it isn't already (setting "Allow bringing the app to the front") |
| `goto/slide [n]` | ⚠️ restarts the show at slide n. With Accessibility: via *Play from Current Slide*, so the whole deck stays reachable. Without it: the show runs from n to the end. The screen flickers briefly. | ✅ n is the number Keynote shows, which leaves out hidden slides |
| `goto/slide/first`, `goto/slide/last` | ✅ | ✅ |
| `goto/section [name]` | ⚠️ as `goto/slide` | ❌ no sections |
| `slide/hide [n]`, `slide/unhide [n]` | ✅ | ✅ n is the slide's position in the deck, counting hidden slides (they have no Keynote number) |
| `slideshow/start [n?]` | ✅ (n: as `goto/slide`) | ✅ (n: as `goto/slide`) |
| `slideshow/start/current` | ✅ | ✅ |
| `slideshow/start/section [name]` | ✅ | ❌ |
| `slideshow/end` | ✅ | ✅ |
| `slideshow/black [0/1?]`, `slideshow/white [0/1?]` | ✅ | ⚠️ key press (needs Accessibility); state is tracked by KeyPoint, not read back. `next` and `previous` then only bring the slide back; `goto` and `start` bring it back and move |
| `slideshow/laserpointer` | ❌ | ❌ |
| `slideshow/pause`, `slideshow/resume` | ✅ | ❌ |
| `media/play`, `pause`, `playpause`, `stop` | ✅ first media item on the current slide | ❌ |
| `media/goto/position/fromstart`, `forward`, `back [ms]` | ✅ | ❌ |
| `media/goto/position/beforeend [ms]`, `percent [0-100]` | ✅ once the clip length is known (see below) | ❌ |
| `media/goto/bookmark/next`, `previous` | ✅ | ❌ |
| `presentations/activate [name]` | ⚠️ needs Accessibility (uses the Window menu) | ✅ |
| `files/setpath`, `list`, `open`, `close`, `close/force`, `close/save` | ✅ needs "Allow file open/close" turned on in the menu on the Mac | ✅ same |
| `actions/enable`, `actions/disable` | ✅ | ✅ |
| `feedbacks/enable`, `disable`, `refresh` | ✅ | ✅ |

`actions/disable` ignores everything except `actions/enable` and `/keypoint/ping`. During a show, `slideshow/start` restarts it in PowerPoint; in Keynote it jumps to the slide.

Files: the active folder is relative to the home folder (default `Desktop/KeyPoint OSC`). Paths with `..`, `~` or subfolders in file names are rejected. `.pptx`, `.ppt` and `.key` files are listed, and each opens in the matching app. `files/close` refuses to close a presentation with unsaved changes; `close/force` discards them; `close/save` saves over the file first.

## Feedback

Sent only when a value changes. `feedbacks/refresh` (or a new controller connecting) resends everything.

| Address | PowerPoint | Keynote |
|---|---|---|
| `v2/event [type] [args]`: `add_in_startup`, `presentation_open`, `presentation_close`, `window_activate`, `slideshow_begin`, `slideshow_end`, `slideshow_next_slide`, `slideshow_next_build` | ✅ | ✅ |
| `v2/presentations` (JSON array), `v2/presentation` (JSON, string + UTF-8 blob) | ✅ incl. sections | ✅ (`sections` is null) |
| `v2/files/enabled`, `v2/files/activefolder[/fullpath]`, `v2/files` (after `files/list`) | ✅ | ✅ |
| `presentation/name`, `presentation/slides/count[/visible]` | ✅ | ✅ |
| `slideshow/state` (`edit`, `running`, `paused`) | ✅ | ✅ (never `paused`) |
| `slideshow/currentslide`, `slideshow/slidesremaining` | ✅ | ✅ the slide number is the one Keynote shows, which leaves out hidden slides (also in the `slideshow_begin` and `slideshow_next_*` events) |
| `slideshow/builds/count`, `remaining` | ✅ count = clicks, from the saved file (effects set to With/After Previous don't count); if the file doesn't match the open slide, every effect counts | ✅ count = On Click build steps, from the saved file; left out while the deck has unsaved changes |
| `slideshow/builds/position` | ⚠️ counted from KeyPoint's own next/previous; clicks made directly on the Mac aren't seen | ⚠️ same, plus clicker keys and PerfectCue presses when those are on; unknown after stepping back onto a slide only if the count isn't known |
| `slideshow/notes` (ASCII, CR line breaks), `slideshow/notes-utf8` (blob) | ✅ | ✅ |
| `slideshow/section/index`, `name`, `slidesremaining` | ✅ | ❌ |
| `slideshow/media/state`, `position` | ✅ updated about 3 times a second while playing | ⚠️ estimated: a timer from when the saved file says the movie starts (see below) |
| `slideshow/media/duration`, `durationtrimmed`, `startpoint`, `endpoint`, `remaining` | ✅ read from the saved file (see below) | ⚠️ length and trims read from the saved file; `remaining` is estimated |

Media length (PowerPoint): PowerPoint's scripting doesn't report clip length, so KeyPoint reads it from the saved `.pptx`. It finds the slide's first video or audio item, then measures the embedded copy, or the linked file if it can reach it. This takes up to about a second the first time a slide is shown, and the result is cached until the file is saved again. Trims made in PowerPoint (Playback > Trim) are applied:
- `duration` is the file's length.
- `durationtrimmed` is the length that plays.
- `startpoint` and `endpoint` are the trim points within the file.
- `position` counts from the trimmed start, so `remaining` = `durationtrimmed` − `position`.

There are three limits:
- Unsaved changes to a video aren't seen until the deck is saved.
- `.ppt` files and online videos have no length.
- A linked file that can't be found has no length.

Media time (Keynote), **estimated only**: Keynote's scripting reports a slide's movie file name and loop setting, but not whether it's playing or where it is. KeyPoint reads the saved `.key` for the rest: the slide's build order (when the movie's Start Movie step runs: after the transition, on a click, or after/with another build, with delays and build durations), the movie's trims, and "Play movie across slides". It then runs a timer from that point and reports it as the position. A start on a click counts only clicks sent through KeyPoint (`next`), clicker keys pressed on this Mac (`/keypoint/keyboard/enable`), or PerfectCue presses reported by a PerfectCue bridge (`/keypoint/perfectcue/enable`). Until the estimated start, `state` is `notready` and `remaining` is the full playable length. This is not a live reading of the movie: pausing, skimming and clicks made on the Mac aren't seen. If the saved file doesn't match the open deck (unsaved changes) or can't be read, the timer starts when the slide appears and trims aren't applied. With several movies or audio clips on a slide, the values follow the one most recently started while it plays, then the next one still to start, then the last one. Once the movie should have ended, `state` is `stopped` and `remaining` is 0. For a looping movie, the timer starts again on each pass. `duration` is the measured length of the media file; `startpoint`/`endpoint` are the trim points. Media actions still aren't supported in Keynote.

Under `/keypoint`, a slide without media sends `slideshow/media/state ""`. An unknown length sends `""` for the length values, and unknown build values send `""` too, so clients can clear them.

## KeyPoint-only messages

| Address | Direction | Meaning |
|---|---|---|
| `/keypoint/ping` | to KeyPoint | Replies `/keypoint/pong [version]` to the sender, also while actions or feedback are off |
| `/keypoint/app/select [auto\|powerpoint\|keynote]` | to KeyPoint | Which app to control |
| `/keypoint/app [powerpoint\|keynote\|none]` | feedback | App in use |
| `/keypoint/capabilities [JSON array]` | feedback | What the app in use supports (`navigate`, `gotoSlide`, `sections`, `media`, `blackWhite`, …) |
| `/keypoint/slideshow/overlay [none\|black\|white]` | feedback | Black/white screen state (Keynote: as last set by KeyPoint) |
| `/keypoint/keyboard/enable` | to KeyPoint | Watch this Mac's keyboard for clicker keys (needs Input Monitoring on the Mac). Keys are learned in the menu. |
| `/keypoint/keyboard/disable` | to KeyPoint | Stop watching |
| `/keypoint/keyboard/enabled [true\|false]` | feedback | Watching is switched on |
| `/keypoint/keyboard/permission [true\|false]` | feedback | Input Monitoring is granted |
| `/keypoint/perfectcue/enable ["host"] [port]` | to KeyPoint | Listen to a PerfectCue bridge (default `perfectcue.local` 5100). Host and port are optional and kept for next time; an empty string keeps the current host. |
| `/keypoint/perfectcue/disable` | to KeyPoint | Stop listening |
| `/keypoint/perfectcue/enabled [true\|false]` | feedback | Listening is switched on |
| `/keypoint/perfectcue/connected [true\|false]` | feedback | Connected to the bridge |
| `/keypoint/slideshow/media/estimated [true\|false]` | feedback | `true` when the media values are KeyPoint's estimate (Keynote), not read from the app. The capability list then includes `mediaEstimated`. |

All other feedback is the same as in OSCPoint format, under `/keypoint/` instead of `/oscpoint/`.
