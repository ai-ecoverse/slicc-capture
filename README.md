# slicc-capture

Screenshots and screen recordings for SLICC, with the options of macOS's `screencapture(1)`. In SLICC, `screencapture` asks the user to pick a screen, window or tab in Chrome's `getDisplayMedia` picker. It then writes a PNG, JPEG or WebP, copies the image to the clipboard (`-c`), shows it inline in the agent's tool result (`-P`, the browser's version of Preview), or records a WebM or MP4 video (`-v`, `-V`). A file named `-` is standard output.

`sccapture` is the same command under a name that works everywhere. In SLICC it is `screencapture`, and on macOS, Linux and Windows it hands off to the platform's own screenshot tool (see [On a host](#on-a-host)). It never shadows the host's own `screencapture`.

```sh
screencapture shot.png
screencapture -c
screencapture -P
screencapture -T 3 -R 0,0,800,600 -t jpg crop.jpg
screencapture -V 10 -g talk.webm
screencapture - | upload
```

## Why it exists

In SLICC, an agent's commands run in a [slicc-kernel](https://github.com/ai-ecoverse/slicc-kernel) worker, and a worker can't see the screen. Only the page can call `getDisplayMedia`, and only after the user clicks. slicc-capture gives that a familiar command line. The command sends a request over the kernel's [`/dev/embedder`](https://github.com/ai-ecoverse/slicc-kernel#devembedder). [slicc-bios](https://github.com/ai-ecoverse/slicc-bios#requests-from-programs-devembedder) shows a prompt and keeps protected surfaces out, and this package's [page module](#the-page-module) takes the frame or records the video. Nothing is captured unless the user chooses it in the prompt and the picker.

On a host, the same `sccapture` command line runs `screencapture`, grim, gnome-screenshot, ImageMagick `import`, scrot or PowerShell, so a script or a skill can use one command everywhere.

## Install

In SLICC, install it with pnpm. The package declares `screencapture` and `sccapture` in `slicc.commands` (POSIX `sh` scripts in `bin/`), so installing it puts both in `/usr/bin`:

```sh
pnpm add -g @ai-ecoverse/slicc-capture
```

They need slicc-kernel 1.153.0 or later, for [`/dev/embedder`](#the-request) (`engines.slicc-kernel` is `>=1.153.0`). An older kernel refuses them with exit 126 and `<cmd>: @ai-ecoverse/slicc-capture@<version> needs slicc-kernel >=1.153.0; this kernel is <version>`.

On a host, the installer puts `sccapture` in `~/.local/bin` and runs it with Node 24 or later. When no such Node is on `PATH`, it downloads one from nodejs.org and checks it against `SHASUMS256.txt`:

```sh
curl -fsSL https://get.sliccy.ai/slicc-capture | sh
```

On Windows, in PowerShell:

```powershell
irm https://get.sliccy.ai/slicc-capture.ps1 | iex
```

The same installers also come straight from the release, as `https://github.com/ai-ecoverse/slicc-capture/releases/latest/download/install.sh` and `install.ps1`. To pass options to `install.sh`, put them after `sh -s --`, as in `curl -fsSL https://get.sliccy.ai/slicc-capture | sh -s -- --version 1.2.0 --dir ~/bin`. For `install.ps1`, use a script block: `& ([scriptblock]::Create((irm https://get.sliccy.ai/slicc-capture.ps1))) -Version 1.2.0`. On Windows the launchers are `sccapture.ps1` and `sccapture.cmd`, and the installer adds the bin directory to the user's `PATH`. [The installer](#the-installer) has the details.

With npm, on a machine with Node 24 or later:

```sh
npm install -g @ai-ecoverse/slicc-capture
sccapture shot.png
```

To run it without installing: `npx -p @ai-ecoverse/slicc-capture sccapture shot.png`.

## Where to go next

- **Every option, in SLICC and on each host:** [Options](#options).
- **What a capture in SLICC prints and its errors:** [In SLICC](#in-slicc).
- **Embedding the page side in a page of your own:** [The page module](#the-page-module), and [slicc-bios](https://github.com/ai-ecoverse/slicc-bios#requests-from-programs-devembedder) for the prompt and guards seven puts in front of it.
- **Cameras and microphones:** [slicc-media](https://github.com/ai-ecoverse/slicc-media#capture)'s `media` records them through this package's [`capture.camera` and `capture.devices`](#the-camera-and-the-devices).
- **How the agent shows an image:** [slicc-agent](https://github.com/ai-ecoverse/slicc-agent#bash-and-files-on-slicc-kernel) ("Images from command output").
- **Text on the clipboard:** [slicc-clipboard](https://github.com/ai-ecoverse/slicc-clipboard).
- **The installer shared with slicc-open, slicc-audio and slicc-man:** [The installer](#the-installer), from [slicc-open](https://github.com/ai-ecoverse/slicc-open#the-installer).

---

## Reference

Everything from here on is the spec. The code and the tests in `test/integration/` follow it.

## Commands

| command | where | what |
| --- | --- | --- |
| `screencapture` | SLICC | captures through seven's page, as below |
| `sccapture` | SLICC | the same as `screencapture` |
| `sccapture` | macOS, Linux, Windows | hands off to the platform's tool, as in [On a host](#on-a-host) |

```
usage: screencapture [-acdgimorvwxACPW] [-t format] [-T seconds] [-R x,y,w,h] [-D display] [-J style] [-V seconds] [-G id] [file | -]
```

Short options group (`-xc`), a value may be attached or separate (`-T3`, `-T 3`), and `--` ends the options. `--clipboard` is `-c`, `--view` is `-P`, and `-v` records a video, as on macOS. `-h` or `--help` anywhere prints the help to stdout, exit 0: the usage, one line on what the command captures with, a line per option it takes, `--version`, `--upgrade` and `--help`, a line on `-`, then the no-ops (`-a, -d, -i, -o, -r, -x` in SLICC). [`--version` and `--upgrade`](#--upgrade) must be the only argument, else `<cmd>: <opt>: takes no other arguments` and the usage on stderr, exit 2. An option without its value is `<cmd>: <opt>: option requires a value` and the usage on stderr, exit 2.

### In SLICC

`screencapture file` sends a `capture.screen` request on `/dev/embedder` ([below](#the-request)). `getDisplayMedia` needs a user gesture, so the page first shows a prompt, `screencapture wants to capture your screen`, with **Choose…** (which opens Chrome's picker) and **Cancel**. After the pick, the page waits `-T` seconds if given, takes one frame, crops it to `-R` if given, encodes it and stops the capture. The command writes the bytes unchanged, and replaces an existing file only once the capture has arrived.

- **The file:** PNG, JPEG or WebP, by `-t`, else the extension (`.png`, `.jpg` or `.jpeg`, `.webp`), else PNG; JPEG and WebP at quality 0.92. Success prints `captured <n> KB to <file>`.
- **`-c`:** copies a PNG to the clipboard as `image/png` with a `clipboard.write` request, which seven's embedder (slicc-bios) answers; [slicc-clipboard](https://github.com/ai-ecoverse/slicc-clipboard)'s `/dev/clipboard` stays text only. Prints `captured <n> KB to clipboard`. A file and `-t` are ignored, as with macOS's `-c`. The `clipboard.write` request goes out before the prompt, so a page that doesn't answer it fails at once, without a capture.
- **`-P`:** prints one line `<img:<absolute path>>` on stdout, which `@ai-ecoverse/slicc-agent` 7.7.0 or later replaces with the image in the tool result ([Images from command output](https://github.com/ai-ecoverse/slicc-agent#bash-and-files-on-slicc-kernel): read with the caller's own permissions, at most 4 per command, never in a run a guest started or that inherited guest or lick taint); an older agent shows the line itself. With a file, `-P` writes it and prints its marker; without one, it writes a new `${TMPDIR:-/tmp}/screencapture-XXXXXX.<type>`, leaves it for the agent, and prints its marker; with `-c`, it copies, prints `captured <n> KB to clipboard`, then the marker of such a file. Images only: `-P` with `-v` is `screencapture: -P: not with -v in SLICC`, exit 2.
- **`-v`, `-V <seconds>`, `-J video`:** record what the user picks with `MediaRecorder`, as WebM (VP9, else VP8, with Opus) or MP4 (H.264, with AAC, else Opus): `-t webm` or `mkv`, `-t mp4`, `mov` or `m4v`, else the extension, else WebM. A `.mov` is an MP4, which QuickTime plays. An image's extension (`.png`, `.jpg`, `.jpeg`, `.webp`) is refused: `screencapture: -v: shot.png is an image: record to a .webm or .mp4, or use -P to show a capture inline`, exit 2. `-V` records that many seconds (a positive number, else `-V: invalid duration: <value>`) and implies `-v`. `-v` alone records until **Stop sharing**, `SIGINT` (^C), `SIGTERM` (`timeout`) or `SIGHUP`, which keep what arrived: the page sends 250 ms chunks, so up to the last quarter second is lost, and the WebM has no duration in its header. A signal before anything arrived is `screencapture: interrupted`, exit `128 + n`. `-T` waits after the picker, before recording. `-C`, `-m`, `-D`, `-w` and `-W` are hints as for an image; `-R` (`-R: not with -v in SLICC`) and `-c` (`-c: not with -v`) are refused. Success prints `captured <n> KB to <file>`; a page that sends nothing is `screencapture: the page sent no video`, exit 1.
- **Audio:** `-A` asks the picker for the shared tab's or screen's audio (`audio: true`; Chrome shows a **Share audio** switch, and if the user leaves it off the page says `no audio was shared` and records without). `-g` adds the default microphone, `-G <id>` the one with that `deviceId` (letters, digits and `+/=_.-`, else `-G: invalid audio input: <value>`). Two sources are mixed into one track. Each needs `-v` (`<opt>: needs -v`, exit 2). A refused microphone permission is `user cancelled, permission denied, or the surface is protected`. In seven, slicc-bios's guarded `display` asks for audio only for `-A` (the picker still lets the user decide), and for `-g` and `-G`, once its prompt has named the microphone, it passes a guarded `userMedia` for that microphone and no camera.
- **`-`:** a file named `-` (`-- -` too) writes the image or video to stdout and nothing else there. On a terminal it is `screencapture: refusing to write to a terminal: redirect standard output or name a file`, exit 2, before anything is asked; `-P` with it is `-P: not with -`. With `-c`, `-` is ignored like any file.
- **No file:** without a file, `-c` or `-P`: `screencapture: output file required (or use -c for clipboard)` and the usage on stderr, exit 2.

Errors, on stderr:

| error | exit |
| --- | --- |
| `screencapture: user cancelled, permission denied, or the surface is protected` (`EACCES`: **Cancel**, a closed picker, a refused capture, or a surface the embedder refused) | 1 |
| `screencapture: timed out waiting for the picker` (no answer within 5 minutes; the page's message) | 1 |
| `screencapture: browser APIs are unavailable in this environment` (`ENOTSUP` for the header: no page answers `capture.screen`) | 1 |
| `screencapture: screen capture is not supported in this browser` (`ENOTSUP` from the page without a message: no `getDisplayMedia`) | 1 |
| `screencapture: -R: rectangle outside the capture` (the page's message) | 1 |
| `screencapture: <message>` (any other page error, `EIO` or `ENOENT`: its message's first line, else the errno's text, such as `I/O error`) | 1 |
| `screencapture: the page sent no image` (an empty reply), or `the page sent no video` | 1 |
| `screencapture: interrupted` (`SIGHUP`, `SIGINT` or `SIGTERM` during the request: the reader stops, the page's `signal` aborts with `interrupted` and removes its temporary files, and no file is written) | `128 + n` |
| `screencapture: failed to write file: <file>: <message>` | 1 |
| `screencapture: failed to create a temporary directory in <dir>` (before the request: `mktemp -d` failed in `$TMPDIR`, else `/tmp`; nothing is sent or written) | 1 |
| `screencapture: failed to create a temporary file in <dir>` (`-P` without a file, after the capture; no file, no marker; with `-c`, the copy is already made) | 1 |
| `screencapture: failed to copy to clipboard: this page does not copy images (no clipboard.write)` (`ENOTSUP`: no page answers `clipboard.write`) | 1 |
| `screencapture: failed to copy to clipboard: <message>` (the page's message, else the errno's text) | 1 |
| `screencapture: /dev/embedder not available (needs slicc-kernel >= 1.153.0)` (a kernel without the device) | 1 |
| `screencapture: unknown option: <arg>`, then the usage | 2 |
| `screencapture: <opt>: not supported in SLICC` | 2 |
| `screencapture: -t <format>: not supported in SLICC` | 2 |
| `screencapture: -T: invalid delay: <value>`, `-R: invalid rectangle: <value>`, `-D: invalid display: <value>`, `-J: invalid style: <value>` | 2 |
| `screencapture: more than one file: not supported in SLICC` | 2 |
| `screencapture: -V: invalid duration: <value>`, `-G: invalid audio input: <value>` | 2 |
| `screencapture: -g: needs -v` (and `-G`, `-A`), `-c: not with -v`, `-P: not with -v in SLICC`, `-R: not with -v in SLICC` | 2 |
| `screencapture: refusing to write to a terminal: redirect standard output or name a file`, `-P: not with -` | 2 |
| `screencapture: failed to write to standard output` | 1 |

As `sccapture`, messages start with `sccapture:`. A progress line from the page (`progress(line)`) reaches stderr as `<cmd>: <line>` while the command waits.

### The request

The commands run in a kernel worker, which has no `getDisplayMedia`, so they ask seven's page over [`/dev/embedder`](https://github.com/ai-ecoverse/slicc-kernel#devembedder) (slicc-kernel 1.153.0): one open file description per request, a JSON header line `{ kind, …options }`, then the body, and the reply read to end-of-file. The page side is [the page module](#the-page-module), which slicc-bios registers for `capture.screen` and wraps with its prompt, user activation, `selfBrowserSurface: 'exclude'` and a check of the picked surface against protected origins.

**`capture.screen`:** a plain JSON header, no body; the reply is the encoded bytes and nothing else. The command opens the device read-write (`exec 3<>/dev/embedder`), writes the header from a child `sh` that stays until the reply is read (so progress reaches stderr), and reads the reply with a background `cat <&3`, so a signal can stop it.

| header field | value | from |
| --- | --- | --- |
| `kind` | `"capture.screen"` | |
| `type` | `"image/png"`, `"image/jpeg"` or `"image/webp"`; with `-v`, `"video/webm"` or `"video/mp4"` | `-t`, else the file's extension, else PNG (WebM with `-v`); always PNG with `-c` |
| `quality` | `0.92`, only for JPEG and WebP | |
| `cursor` | `"always"` or `"never"`, for `getDisplayMedia`'s `cursor` | `-C` |
| `surface` | `"monitor"` or `"window"`, absent without one, for `displaySurface` (a hint: the user still picks) | `-m` and `-D` give `"monitor"`; `-w`, `-W` and `-J window` give `"window"`; the last one wins |
| `delay` | seconds as a JSON number (`3`, `0.5`), absent without `-T`; waited after the picker | `-T` |
| `rect` | `{ "x", "y", "width", "height" }`, whole numbers in the frame's pixels, absent without `-R`; outside the frame, rejected with `-R: rectangle outside the capture`; not with a video type | `-R` |
| `duration` | seconds as a JSON number, absent without `-V`; the page stops recording after that long | `-V` |
| `system` | `true`, absent without `-A`: `audio: true` for `getDisplayMedia` | `-A` |
| `microphone` | `true` for the default microphone, or a `deviceId` string, absent without `-g` and `-G` | `-g`, `-G` (the last one wins) |

`screencapture -C -T 2 -R 0,0,800,600 shot.jpg` sends `{"kind":"capture.screen","type":"image/jpeg","quality":0.92,"cursor":"always","delay":2,"rect":{"x":0,"y":0,"width":800,"height":600}}`; `screencapture -V 5 -g talk.webm` sends `{"kind":"capture.screen","type":"video/webm","cursor":"never","duration":5,"microphone":true}`.

For a video type the reply is a stream: the page answers when recording starts, with `progress('recording…')` (`recording for <n> s…` with a `duration`), sends each `MediaRecorder` chunk as it comes, and ends the reply when recording stops (the `duration`, **Stop sharing**). A signal stops the command's reader, which aborts the request (`interrupted`), and the page stops the recorder.

The page rejects with a `NotAllowedError` or `AbortError` for **Cancel**, a closed picker, a refused permission or a protected surface (`EACCES`); a `NotSupportedError` without `getDisplayMedia` (`ENOTSUP`); and any other error, such as a `TimeoutError` `timed out waiting for the picker` after 5 minutes, with the message the command prints (`EIO`). It aborts the capture when its `signal` does.

**`clipboard.write`:** `-c` sends `{"kind":"clipboard.write","type":"image/png"}` with the PNG as the body, and reads the empty reply to end-of-file. slicc-bios answers it; with no page that does, the header write fails with `ENOTSUP`. The device is opened read-write and the reply read only after the whole body is written, so only a page that answers without reading the body could block a body over 1 MiB; the embedder's handler reads it.

### The page module

`@ai-ecoverse/slicc-capture/page` is that page module: one plain ES module (`page/index.mjs`), with no build step and no dependencies, which runs in Chrome and loads in Node. It answers `capture.screen`, and [`capture.camera` and `capture.devices`](#the-camera-and-the-devices), which slicc-media's `media` sends; `clipboard.write` is the embedder's own.

```js
import capture, { create, handle, kinds } from '@ai-ecoverse/slicc-capture/page';

createKernel({
  requests: {
    kinds: capture.kinds,
    handle: (request) =>
      capture.handle({
        ...request,
        display: guardedGetDisplayMedia,
        userMedia: guardedGetUserMedia,
        devices: () => navigator.mediaDevices.enumerateDevices(),
      }),
  },
});
```

- **Exports:** `kinds` is `{ 'capture.screen': {}, 'capture.camera': {}, 'capture.devices': {} }`, with no policy; `handle(request)` is a [`/dev/embedder` hook](https://github.com/ai-ecoverse/slicc-kernel#devembedder)'s `handle`; the default export is `{ kinds, handle }`; `MAX_UNREAD` is the 64 MiB cap on a recording's unread chunks. `create({ ImageCapture, OffscreenCanvas, document, MediaRecorder, MediaStream, AudioContext, navigator, timeout })` returns another `{ kinds, handle }` that uses those instead of the page's globals, with `timeout` (ms, 5 minutes by default) for the picker.
- **The kind:** `handle` answers the request's `kind`, `capture.screen` when it has none; another kind rejects with a `NotSupportedError` `unsupported kind: <json>` (`ENOTSUP`).
- **`display` is required:** the request is the kernel's (`{ kind, options, body, stamp, signal, progress }`) plus `display(constraints)`, the embedder's `getDisplayMedia`, resolving to a `MediaStream`. The module never calls `navigator.mediaDevices.getDisplayMedia` itself. Without `display`, or without `OffscreenCanvas` and a way to grab a frame (`ImageCapture`, else `document`), it rejects with a `NotSupportedError` `screen capture is not supported in this browser` (`ENOTSUP`).
- **`userMedia` is required for a microphone:** a header with `microphone` also needs `userMedia(constraints)`, the embedder's `getUserMedia`, guarded as `display` is. The module never calls `navigator.mediaDevices.getUserMedia` either; without `userMedia` it rejects before `display` with a `NotSupportedError` `this page does not record the microphone` (`ENOTSUP`), printed as `screencapture: this page does not record the microphone`.
- **The header:** `type` (PNG by default), `quality`, `cursor`, `surface`, `delay`, `rect`, `duration`, `system` and `microphone` as in [the table above](#the-request); other keys are ignored. Before `display` is called, `rect` with a video type rejects with a `NotSupportedError` `rect: not with video`, a `type` it doesn't encode with a `NotSupportedError` `unsupported type: <type>`, and a value of the wrong shape with a `TypeError` `invalid <field>: <json>` (`EIO`). Wrong shapes include a `type` that isn't 1 to 64 printable ASCII characters, a `delay` or `duration` over 2147483 seconds (what a timer holds), and a `microphone` string that isn't 1 to 256 of letters, digits and `+/=_.-`. The `<json>` is left out (`invalid <field>`) when it is over 64 characters or holds a control, format or line-separator character, in a value or a key, so a hostile header never reaches the program's terminal.
- **The capture:** after `progress('waiting for the picker…')` it calls `display({ video: { cursor, displaySurface }, audio: false })`, with each field only when the header has it (`surface` as `displaySurface`). No stream within the timeout rejects with a `TimeoutError` `timed out waiting for the picker`; no video track with a `NotFoundError` `the capture has no video track` (`ENOENT`); a track that has ended, or ends before the frame (**Stop sharing**), with an `AbortError` `the capture was stopped` (`EACCES`). With a `delay`, it says `waiting <delay> s…` and waits. It grabs one frame with `ImageCapture.grabFrame()`, else from a muted `<video>` once it has data, crops it to `rect` (outside the frame: a `RangeError` `-R: rectangle outside the capture`), draws it on an `OffscreenCanvas` and encodes it with `convertToBlob({ type, quality })`. A browser that encodes another type than asked rejects with a `NotSupportedError` `<type> is not supported by this browser`. It resolves with the bytes, a `Uint8Array`.
- **Recording:** for `video/webm` or `video/mp4`, it needs `MediaRecorder` and `MediaStream` (else `screen capture is not supported in this browser`) and, checked before the picker, a `mimeType` that `MediaRecorder.isTypeSupported` takes (else `<type> is not supported by this browser`): `video/webm;codecs=vp9`, `vp8`, then `video/webm`, or `video/mp4;codecs=avc1`, then `video/mp4`; with audio the same with `,opus` (MP4: `,mp4a.40.2`, then `,opus`). It asks for `audio: true` with `system`, and for `microphone` calls `userMedia` with `{ audio: true, video: false }` or `{ audio: { deviceId: { exact: id } }, video: false }`; more than one audio track is mixed through an `AudioContext`. It resolves with a `ReadableStream` of the chunks (`start(250)`), which ends after the recorder's `stop`: at the `duration`, when the video track ends, or when the reader cancels. A recorder `error` errors the stream (`the recording failed` without a message of its own). At most 64 MiB (`MAX_UNREAD`) of chunks the program hasn't read are kept, counted with a `ByteLengthQueuingStrategy` so what is read is freed; a chunk past that errors the stream with `the program reads too slowly` (`EIO`) and stops the recorder, as an abort does. Every track, the microphone's and the mix's included, is stopped and the `AudioContext` closed when the recording ends, when `signal` aborts, and when it fails to start (the mix, the `MediaRecorder` or its `start` throws), which rejects with that error.
- **Stopping:** every track is stopped when `handle` settles, however it settles, and so is a stream that `display` delivers after the timeout or an abort. When `signal` aborts, `handle` rejects with an `AbortError` carrying the reason's message (`interrupted`, `closed`, or the embedder's own).

### The camera and the devices

`capture.camera` takes a still or records a video from a camera, and `capture.devices` lists cameras and microphones, for [slicc-media](https://github.com/ai-ecoverse/slicc-media#capture)'s `media` (its avfoundation, v4l2 and dshow inputs). The header is plain JSON with no body.

| header field | value |
| --- | --- |
| `kind` | `"capture.camera"` |
| `type` | `"image/png"` (the default), `"image/jpeg"` or `"image/webp"` for a still; `"video/webm"` or `"video/mp4"` for a video |
| `quality` | 0 to 1, for `convertToBlob` |
| `device` | a `deviceId` from `capture.devices`: 1 to 256 of letters, digits and `+/=_.-`; absent for any camera |
| `width`, `height` | whole numbers, 1 to 16384 |
| `frameRate` | a number above 0, at most 1000 |
| `exact` | `true` makes `width`, `height` and `frameRate` `exact:` constraints; else they are `ideal:` |
| `warmup` | seconds to wait once the camera is live, before a still's frame (`1.5` by default, `0` to skip; at most 2147483) |
| `duration` | seconds to record a video (absent: until the request ends) |
| `microphone` | `true` for the default microphone, or its `deviceId` (as `device`), recorded with a video in the same `userMedia` call; ignored for a still |

- **`userMedia` is required:** the embedder's guarded `getUserMedia`, as for the screen's microphone. Checked in order, all before `userMedia` is called: the header, as for the screen (`TypeError` `invalid <field>`, `NotSupportedError` `unsupported type: <type>`); then without `userMedia`, a `NotSupportedError` `this page does not record the camera` (`ENOTSUP`); without `OffscreenCanvas` and a way to grab a frame for a still, or `MediaRecorder` and `MediaStream` for a video, a `NotSupportedError` `camera capture is not supported in this browser`; then the `mimeType`.
- **One call:** `userMedia` is called once per request, with `{ video, audio }` and no other keys, so one prompt covers camera and microphone. `video` is `true`, or `{ deviceId: { exact: device }, width: { ideal: w }, height: { ideal: h }, frameRate: { ideal: r } }` with only the fields the header has (`exact:` for all three with `exact: true`); `audio` is `false`, or for a video with `microphone`, `true` or `{ deviceId: { exact: id } }`. The module sends no progress while it waits and sets no timeout: the embedder says when a click is needed, and its wait times out.
- **A still:** it waits `warmup` seconds once the stream is live, so the camera settles its exposure, grabs one frame (`ImageCapture.grabFrame()`, else a muted `<video>`), encodes it on an `OffscreenCanvas` with `quality`, and resolves with the bytes, a `Uint8Array`.
- **A video:** recorded as the screen is (the same `mimeType` choice, `start(250)`, the `MAX_UNREAD` cap and `the program reads too slowly`), with the camera's and microphone's tracks from the one stream, so nothing is mixed. It says `recording…` (`recording for <n> s…` with a `duration`), and the stream ends at the `duration`, when the camera's track ends, or when the reader cancels.
- **Errors:** `userMedia`'s `NotFoundError`, or a stream without a video track, rejects with a `NotFoundError` `no camera` (`no camera or microphone` when it asked for both; `ENOENT`). An `OverconstrainedError` rejects with a `NotSupportedError` `no camera matches the <field> asked for` (`ENOTSUP`), `<field>` being `device`, `width`, `height` or `frameRate` by the error's `constraint`, else `constraints`. A track that has ended, or ends during the warmup, rejects with an `AbortError` `the camera was stopped` (`EACCES`). `NotAllowedError` and `AbortError` pass through (`EACCES`), anything else with its message (`EIO`).
- **Stopping:** every track is stopped when a still settles, when the recording ends, fails or fails to start, when `signal` aborts, and when `userMedia` delivers a stream after an abort.

`capture.devices` has no header fields and opens nothing, so it never prompts. It calls the request's `devices()`, the embedder's `enumerateDevices`, else `navigator.mediaDevices.enumerateDevices()` (without either, a `NotSupportedError` `this page does not list devices`), and replies with one tab-separated line per device, cameras first, then microphones, each in `enumerateDevices()` order:

```
video\t<deviceId>\t<label>
audio\t<deviceId>\t<label>
```

Only `videoinput` and `audioinput` are listed, without Chrome's `default` and `communications` entries, and without a device whose `deviceId` isn't a string of letters, digits and `+/=_.-`. Before the page holds a grant, Chrome lists one camera and one microphone with an empty `deviceId` and label (`video\t\t`); those stay, so the first camera can still be asked for. Control, format and line-separator characters in a label become spaces.

**What slicc-bios does around it** ([details](https://github.com/ai-ecoverse/slicc-bios#requests-from-programs-devembedder)): bios registers its own `kinds` table, a superset of the module's, ignores the module's policies, and calls `handle` only after its own checks pass. It owns the prompt, the user activation, the session tag and the protected origins. Its `display` adds `selfBrowserSurface: 'exclude'` and rejects with a `NotAllowedError` when the picked surface's capture handle matches a protected origin. Its `signal` also aborts when the prompt is withdrawn. Its `userMedia` takes only the microphone a recording names, or exactly the camera constraints above, and it passes its own `devices`.

### Options

Every option of macOS's `screencapture`, in SLICC and with `sccapture` on each host. On macOS, `sccapture` passes the options to `screencapture` unchanged, except where the macOS column says otherwise. "No-op" means accepted, changing nothing. "Not supported" means `<cmd>: <opt>: not supported in SLICC` (or `on Linux`, `on Windows`, `on macOS`) on stderr, exit 2, before anything is captured. "Not with `<tool>`" means `sccapture: <opt>: not supported with <tool>`, exit 2, when no tool on `PATH` supports every option given (it names the first one tried).

| option | macOS `screencapture` | SLICC | macOS `sccapture` | Linux `sccapture` | Windows `sccapture` |
| --- | --- | --- | --- | --- | --- |
| `-a` | don't capture attached windows | no-op | passed | no-op | no-op |
| `-A` | with `-v`, record the system audio | the shared audio (`system`) | passed | `@DEFAULT_MONITOR@` (see [Linux](#linux)) | not supported |
| `-b` | capture the Touch Bar | not supported | passed | not supported | not supported |
| `-B <bundleid>` | open in that app | not supported | passed | not supported | not supported |
| `-c` | to the clipboard | a `clipboard.write` request, as `image/png` | passed | see [Linux](#linux) | `Clipboard.SetImage` |
| `-C` | include the cursor | `"cursor": "always"` (else `"never"`), which the browser may not honour | passed | see [Linux](#linux) | draws the cursor into the image |
| `-d` | show errors graphically | no-op | passed | no-op | no-op |
| `-D <display>` | that display (1 is main) | prefers `displaySurface: 'monitor'`; the user picks the screen | passed | not supported | screen *n*: 1 is the primary, then the others in `AllScreens` order; no such screen is `sccapture: -D <n>: no such display`, exit 1 |
| `-g` | with `-v`, record the default audio input | the default microphone | passed | the PulseAudio source `default` | not supported |
| `-G <id>` | with `-v`, record that audio source | the microphone with that `deviceId` | passed | that PulseAudio source | that DirectShow audio device |
| `-i` | interactive, by selection or window | no-op: the picker is the interaction | passed | see [Linux](#linux) | not supported |
| `-J <style>` | start in `selection`, `window` or `video` | `window` as `-W`, `video` as `-v`; `selection` not supported | passed | `selection` as `-s`, `window` as `-w`, `video` as `-v` | not supported |
| `-k` | show clicks in a recording | not supported | passed | not supported | not supported |
| `-l <windowid>` | that window | not supported | passed | see [Linux](#linux) | not supported |
| `-m` | the main monitor only | prefers `displaySurface: 'monitor'`; the user picks the screen | passed | not supported | the primary screen |
| `-M` | open in a new Mail message | not supported | passed | not supported | not supported |
| `-o` | no window shadow | no-op: the browser captures none | passed | no-op | no-op |
| `-p` | default settings, file ignored | not supported | passed | not supported | not supported |
| `-P` | open in Preview | inline in the tool result, as an `<img:<path>>` line (slicc-agent 7.7.0 or later); also `--view` | passed | `xdg-open <file>` afterwards; without it, `sccapture: no viewer found (tried xdg-open)`, exit 1, after the file is written | `Invoke-Item <file>` afterwards |
| `-r` | no dpi metadata | no-op: none is written | passed | no-op | no-op |
| `-R <x,y,w,h>` | that rectangle | crops the frame, in its pixels | passed | see [Linux](#linux) | that rectangle of the virtual screen |
| `-s` | mouse selection only | not supported: use `-R` | passed | see [Linux](#linux) | not supported |
| `-S` | the screen, in window mode | not supported | passed | not supported | not supported |
| `-t <format>` | the image format, `png` by default | `png`, `jpg` or `jpeg`, `webp`; with `-v`, `webm`, `mkv`, `mp4`, `mov`, `m4v`; others not supported | passed | see [Linux](#linux); with `-v`, `mp4`, `mov`, `mkv`, `webm` | `png`, `jpg` or `jpeg`, `bmp`, `gif`, `tiff`; with `-v`, `mp4`, `mov`, `mkv`, `webm`; others not supported |
| `-T <seconds>` | wait before capturing | waits after the picker | passed | `sccapture` waits, then runs the tool | `sccapture` waits, then captures |
| `-u` | show the UI afterwards, file ignored | not supported | passed | not supported | not supported |
| `-U` | the interactive toolbar | not supported | passed | not supported | not supported |
| `-v` | record a video | `MediaRecorder`, until **Stop sharing** or a signal | passed | `wf-recorder` under Wayland, `ffmpeg` (x11grab) under X11, until a signal | `ffmpeg.exe` (gdigrab), until a signal |
| `-V <seconds>` | record a video for that long | the page stops after that long; implies `-v` | passed, with `-v` added | `ffmpeg -t`, or `SIGINT` to `wf-recorder` after that long; implies `-v` | `ffmpeg -t`; implies `-v` |
| `-w` | window selection only | prefers `displaySurface: 'window'` | passed | see [Linux](#linux) | not supported |
| `-W` | start in window selection | prefers `displaySurface: 'window'` | passed | as `-w` | not supported |
| `-x` | no sounds | no-op | passed | no-op | no-op |
| `file ...` | one file per screen | one file; more not supported | passed | one file; more not supported | one file; more not supported |
| `-` | | standard output | a temporary file, then standard output | the same | the same |

`--clipboard` and `--view` are `-c` and `-P` everywhere; on macOS, `sccapture` passes them on as `-c` and `-P`. On Linux and Windows, `-c` with `-v` is `sccapture: -c: not with -v`, and `-g`, `-G` or `-A` without it `sccapture: <opt>: needs -v`, exit 2.

## On a host

Only `sccapture` is installed on a host (the package's `bin`, a small Node script, `host/sccapture.mjs`); the host's own `screencapture`, `grim` and the rest are never shadowed. It runs the platform's tool with a fixed argv and no shell: the first of these, in order, on `PATH` that supports every option given (so on GNOME under X11, `-l` picks `import` over `gnome-screenshot`):

| platform | tool | `-c` |
| --- | --- | --- |
| macOS | `screencapture`, with the options passed through as above | `screencapture -c` |
| Linux, under Wayland (`WAYLAND_DISPLAY` set) | `grim` (with `slurp` to select), else `gnome-screenshot` | `wl-copy --type image/png`, else `xclip -selection clipboard -t image/png` |
| Linux, X11 | `gnome-screenshot`, else ImageMagick `import`, else `scrot` | `xclip -selection clipboard -t image/png` |
| Windows | PowerShell, `powershell.exe` else `pwsh.exe`, with System.Drawing and System.Windows.Forms | `Clipboard.SetImage` |

Videos (`-v`, `-V`, `-J video`) use `screencapture -v` on macOS, `wf-recorder` under Wayland, `ffmpeg` (x11grab) under X11 and `ffmpeg.exe` (gdigrab) on Windows; with none on `PATH`, `sccapture: no screen recorder found (tried wf-recorder)` (or `ffmpeg`, `ffmpeg.exe`), exit 1.

- **The file and its format:** without `-t`, the extension picks the format (on macOS, `sccapture` adds `-t` for `.jpg`, `.jpeg`, `.pdf`, `.tiff`, `.gif` and `.bmp`), else PNG. `-c` copies PNG, and a file, `-t` and `-P` are then ignored, except on macOS, where `screencapture` decides. Success prints nothing, as with `screencapture`.
- **Videos:** without `-V`, recording runs until `sccapture` gets `SIGINT` (^C), `SIGTERM` or `SIGHUP`, which stop the tool the way it finalizes the file: `q` on `ffmpeg`'s stdin, `SIGINT` to `wf-recorder` and `screencapture` (whose own stop, any key, also works: it gets `sccapture`'s stdin). `-V` is `ffmpeg`'s `-t`, `screencapture`'s own `-V`, or `SIGINT` to `wf-recorder` after that long. A stopped recording succeeds, exit 0, once the file isn't empty, whatever the tool's exit code; a tool that fails otherwise has its stderr passed through, exit 1. Without `-t` and an extension it is an MP4 (`-f mp4`, `-m mp4`); `.webm` gets VP9 from `wf-recorder` (`-c libvpx-vp9`), with Opus (`-C libopus`) when it records audio. `ffmpeg` gets `-hide_banner -loglevel error -nostats -y`, its input, the audio inputs, `-t`, `-vf scale=trunc(iw/2)*2:trunc(ih/2)*2 -pix_fmt yuv420p` (so any `-R` plays everywhere), `-f` for `-t` or a file without an extension, and the file. `-P` opens the movie afterwards.
- **`-`:** the capture goes to a temporary file (`capture.<-t>`, else `capture.png`; `capture.mp4` for a video, `capture.mov` on macOS), copied to stdout and removed. A terminal is `sccapture: refusing to write to a terminal: redirect standard output or name a file`, exit 2, before anything runs, and so are `-P` with it (`-P: not with -`) and another file (`-: standard output takes no other file`). A tool that succeeds without writing the file is `sccapture: nothing was captured`, exit 1.
- **A file is required**, as in SLICC (`sccapture: output file required (or use -c for clipboard)`, exit 2), except on macOS with `-p`, `-u`, `-P`, `-M` or `-B`, which `screencapture` handles without one.
- **Errors:** no tool on `PATH` is `sccapture: no screenshot tool found (tried grim, gnome-screenshot)` (the names tried there), exit 1; `-c` without a clipboard tool, `sccapture: no clipboard tool found (tried wl-copy, xclip)`, exit 1. A tool that fails, a cancelled selection included, has its stderr passed through, exit 1. An unknown option is `sccapture: unknown option: <arg>` and the usage, exit 2; an option the table marks unsupported there, `sccapture: <opt>: not supported on <platform>`, exit 2. `-T`, `-R`, `-D` and `-J` are checked as in SLICC, and `-l` takes a window id in decimal or `0x` hex, else `sccapture: -l: invalid window: <value>`, exit 2. The usage names only the platform's options, on macOS, Linux and Windows:

```
usage: sccapture [-abcdgikmoprsuvwxACMPSUW] [-t format] [-T seconds] [-R x,y,w,h] [-D display] [-J style] [-l windowid] [-B bundleid] [-V seconds] [-G id] [file ... | -]
usage: sccapture [-acdgiorsvwxACPW] [-t format] [-T seconds] [-R x,y,w,h] [-J style] [-l windowid] [-V seconds] [-G id] [file | -]
usage: sccapture [-acdmorvxCP] [-t format] [-T seconds] [-R x,y,w,h] [-D display] [-V seconds] [-G id] [file | -]
```

- **Help:** `-h` and `--help` print, to stdout with exit 0, the usage, `Captures the screen with <tool>.`, a line per option the platform takes, and on Linux and Windows `-a, -d, -o, -r, -x`, which do nothing there.
- **Other Unix systems** are treated as Linux.

### Linux

How each option reaches the tool. "Not with `<tool>`" is the error only when no tool on `PATH` supports every option given, naming the first one tried. `<file>` is the file, or a temporary PNG copied with `-c` and deleted.

| option | `grim` | `gnome-screenshot` | `import` | `scrot` |
| --- | --- | --- | --- | --- |
| none | `grim <file>` | `gnome-screenshot -f <file>` | `import -window root <file>` | `scrot -o <file>` |
| `-i`, `-s` | `grim -g <slurp's output> <file>`; without `slurp`, `sccapture: no region selector found (tried slurp)`, exit 1 | `-a` | `import <file>`: click a window or drag a region | `-s` |
| `-w`, `-W` | not with `grim` | not with `gnome-screenshot` | `import <file>` | `-s` |
| `-R x,y,w,h` | `-g "x,y wxh"` | not with `gnome-screenshot` | `-crop wxh+x+y +repage` | `-a x,y,w,h` |
| `-C` | `-c` | `-p` | not with `import` | `-p` |
| `-l <windowid>` | not with `grim` | not with `gnome-screenshot` | `-window <windowid>` | not with `scrot` |
| `-t png`, `jpg` | `-t png`, `-t jpeg`; without `-t`, `-t jpeg` for a `.jpg` or `.jpeg` file, since grim writes PNG whatever the extension | `png` only, else not with `gnome-screenshot` | `png:<file>`, `jpg:<file>`; without `-t`, `png:<file>` for a file without an extension, which `import` can't guess | by the file's extension; a `-t` that differs from it is not with `scrot` |

Videos, with `-v`:

| option | `wf-recorder` (Wayland) | `ffmpeg` (X11) |
| --- | --- | --- |
| none | `wf-recorder -y -f <file>` | `ffmpeg … -f x11grab -draw_mouse 0 -i $DISPLAY <file>` (`:0` without `DISPLAY`) |
| `-i`, `-s` | `-g <slurp's output>` | `-select_region 1` |
| `-w`, `-W`, `-J window` | not with `wf-recorder` | not with `ffmpeg` |
| `-R x,y,w,h` | `-g "x,y wxh"` | `-video_size wxh -i $DISPLAY+x,y` |
| `-C` | not with `wf-recorder` | `-draw_mouse 1` |
| `-l <windowid>` | not with `wf-recorder` | `-window_id <windowid>` |
| `-g`, `-G <source>` | `-a`, `--audio=<source>` | `-f pulse -i default`, `-f pulse -i <source>` |
| `-A` | `--audio=@DEFAULT_MONITOR@`; not with `-g` or `-G` | `-f pulse -i @DEFAULT_MONITOR@`, mixed with `-g` or `-G` by `amix` |
| `-t` | `-m mp4`, `mov`, `matroska`, `webm`; a WebM gets `-c libvpx-vp9`, and `-C libopus` with audio | `-f mp4`, `mov`, `matroska`, `webm` |

Under Wayland, `grim` needs a compositor with wlr-screencopy (sway, Hyprland and other wlroots ones); elsewhere it fails with its own message, so install `gnome-screenshot` there. `import` and `scrot` aren't tried under Wayland, where they would see only XWayland windows.

### Windows

`sccapture` runs `powershell.exe` (else `pwsh.exe`) with `-NoProfile -NonInteractive -STA -EncodedCommand` and a fixed script; the file name and option values reach it as data, in `SCCAPTURE_*` environment variables, never as script. The process is made per-monitor DPI-aware first (system DPI-aware before Windows 10 1703), so a scaled display is captured at its real resolution, even with mixed scales. It copies the virtual screen (every monitor), or the screen `-m`/`-D` names, or the `-R` rectangle of that (`x,y` from the top left of the virtual screen, or of that screen), with `Graphics.CopyFromScreen`, draws the cursor for `-C`, and saves with the `-t` format's `ImageFormat`, or `Clipboard.SetImage` for `-c`.

Videos are `ffmpeg.exe -f gdigrab -draw_mouse 0|1 -i desktop`, with `-offset_x x -offset_y y -video_size wxh` for `-R` (from the primary screen's top left, as gdigrab counts), `-f dshow -i audio=<id>` for `-G`, and `-t` for `-V`; `-m` and `-D` are `sccapture: -m: not supported with ffmpeg.exe`, exit 2. `-P` opens the movie afterwards with `Invoke-Item`, through PowerShell, the file as data.

In PowerShell, quote the rectangle: `sccapture -R '0,0,800,600' shot.png`. Unquoted, `0,0,800,600` is an array, which PowerShell passes to any program, `sccapture.ps1` included, as four arguments. `cmd.exe` needs no quotes. Run from PowerShell 7, `sccapture` captures through Windows PowerShell with pwsh's `PSModulePath` inherited.

### In SLICC, the SLICC commands win

Both `bin` and `slicc.commands` name `sccapture`. As with slicc-clipboard, the kernel ignores a package's `bin` entry for a name the same package declares in `slicc.commands`, and bios removes the `$PNPM_HOME/bin` link pnpm makes for it, so the Node script, which SLICC has no Node to run, never shadows the SLICC command.

## `--upgrade`

Every host command takes `--upgrade`, and no other arguments with it. It runs the latest release's installer (`install.sh`, or `install.ps1` on Windows) with `--dir` set to the command's own directory, so the new version replaces the old one in place, then prints `<cmd>: <old> → <new>` (for example `sccapture: 1.2.0 → 1.3.0`) or `<cmd>: already up to date (<version>)` to stdout, exit 0. A failing installer's stderr is passed through, exit 1. Installed with npm, it prints `npm install -g @ai-ecoverse/slicc-capture@latest` to run, exit 0. In SLICC, it prints `pnpm add -g @ai-ecoverse/slicc-capture@latest` to run, exit 0, and installs nothing. A download that fails prints `sccapture: could not download <url>: <reason>`, one that takes over 60 seconds `sccapture: download timed out`, and with no `sh` (or PowerShell) it prints `sccapture: no shell found to run install.sh (tried sh)`; each exits 1. The commands are `sccapture` on a host and `screencapture` and `sccapture` in SLICC; [How `--upgrade` uses it](#how---upgrade-uses-it) has the details.

`--version` prints the version (`0.1.0`) to stdout, exit 0, on a host and in SLICC, and takes no other arguments. The installers run it to check that the installed command reports the version they installed.

## The installer

slicc-open, slicc-capture, slicc-audio and slicc-man share one installer contract, which [slicc-open's README](https://github.com/ai-ecoverse/slicc-open#the-installer) states in full. slicc-open's `install.sh`, `install.ps1`, `scripts/assets.mjs` and `host/upgrade.mjs` are the reference implementation, and slicc-capture's are copies with the names swapped. The contract is written with placeholders, which for slicc-capture are:

| placeholder | slicc-capture |
| --- | --- |
| `<pkg>` | `slicc-capture` (the npm package is `@ai-ecoverse/<pkg>`, the repo `ai-ecoverse/<pkg>`) |
| `<cmd>` | `sccapture`, each of the package's host commands (its `bin`) |
| `<CMD>` | `SCCAPTURE`, `<cmd>` in upper case with `-` as `_` |

The subsections below summarise each part and link to it.

### Release assets

On release, `scripts/assets.mjs` renames npm's tarball to `<pkg>-<version>.tgz`, copies `install.sh` and `install.ps1` next to it, and writes `SHA256SUMS`. `@semantic-release/github` attaches all four files. It refuses a tarball whose `package.json` has no `bin`, or lacks a file that a `bin` entry names. See [Release assets](https://github.com/ai-ecoverse/slicc-open#release-assets).

### Options and exit codes

| `install.sh` | `install.ps1` | |
| --- | --- | --- |
| `--version VERSION` (or `--version=VERSION`; a leading `v` is dropped) | `-Version VERSION` | the release to install (default: the latest) |
| `--dir DIR` (or `--dir=DIR`) | `-Dir DIR` | where the launchers go (default: `~/.local/bin`; on Windows `%LOCALAPPDATA%\<pkg>\bin`) |
| `--help` (or `-h`) | `-Help` | print the usage to stdout and exit 0 |

Only these flags select anything; no environment variable stands in for them. `install.sh` exits 0 when it installed, 1 when something failed (with `install.sh: <what>` on stderr), and 2 for a usage error. Run through `irm … | iex`, `install.ps1` returns instead of calling `exit`, so it never closes the user's PowerShell. See [Options and exit codes](https://github.com/ai-ecoverse/slicc-open#options-and-exit-codes).

### Node

The launchers run the package with Node 24 or later. The installer uses the first new-enough `node` on `PATH`, or one it downloaded before into `<data>/node`. Failing both, it downloads the newest qualifying LTS release from nodejs.org and checks it against that release's `SHASUMS256.txt`. On musl Linux it asks you to install Node with the package manager. See [Node](https://github.com/ai-ecoverse/slicc-open#node).

### Downloads

`SLICC_INSTALL_BASE_URL` (default: the GitHub release) and `SLICC_NODE_DIST_BASE` (default: `https://nodejs.org/dist`) say where the release assets and the Node archives come from. A tarball whose checksum doesn't match `SHA256SUMS` is refused before anything is unpacked. See [Downloads](https://github.com/ai-ecoverse/slicc-open#downloads).

### Files

Each version is unpacked into `<data>/<version>`, where `<data>` is `${XDG_DATA_HOME:-~/.local/share}/<pkg>`, or `%LOCALAPPDATA%\<pkg>` on Windows. A version replaces the old one only once it is complete, so a failed install never leaves a broken version behind.

The launchers in `DIR` are `<cmd>` (POSIX sh), and on Windows `<cmd>.ps1` and `<cmd>.cmd`. Each starts that version's `host/<cmd>.mjs` with the Node it was installed with, by absolute path, and never evaluates a path. Each sets `<CMD>_INSTALL_DIR`, and sets `NODE_USE_ENV_PROXY=1` (so `fetch` honours `HTTPS_PROXY`, `HTTP_PROXY` and `NO_PROXY`) when it is unset. The Windows launchers leak neither variable into the caller's session, pass arguments through unchanged, and exit with node's exit code. In PowerShell, quote any argument with a comma in it (`sccapture -R '0,0,800,600' shot.png`).

On Windows the installer adds `DIR` to the user's `PATH` and prints the command that removes it again. Elsewhere it prints the `export PATH=…` line to add. It never changes PowerShell's execution policy. When the policy blocks `<cmd>.ps1`, it says so and points to `<cmd>.cmd`. Finally it checks each command's `--version` and prints `<cmd> <version> installed to <launcher>`. See [Files](https://github.com/ai-ecoverse/slicc-open#files).

### How `--upgrade` uses it

`<CMD>_INSTALL_DIR` is how a command knows the installer put it there; without it, the command counts as installed with npm. When it is set, `--upgrade` downloads the installer within 60 seconds and runs it with `--dir <CMD>_INSTALL_DIR` (`-Dir` on Windows), passing the installer's stderr through. It reads the new version from the installer's `<cmd> <version> installed to` line. Commands remove `<CMD>_INSTALL_DIR` from the environment of everything they start. See [How `--upgrade` uses it](https://github.com/ai-ecoverse/slicc-open#how---upgrade-uses-it).

## Development

```sh
npm install
npm run lint
npm test
npm run test:unit
```

- `npm install` also installs the git hooks into this worktree's `node_modules/`, through slicc-shared-web's `slicc-install-hooks` and the committed `.githooks/`.
- `npm run lint`: Biome, the no-comment check and the other [slicc-shared-web](https://github.com/ai-ecoverse/slicc-shared-web) checks, then `shellcheck -s sh` and `dash -n` on `install.sh` and `bin/*`.
- `npm test`: the integration tests in `test/integration/`. `commands.test.mjs` runs the commands on `@ai-ecoverse/slicc-kernel/node` (the newest kernel, pinned exactly, and 1.152.2, which has no `/dev/embedder`) with a fake `capture.screen` and `clipboard.write` handler; `page.test.mjs` and `camera.test.mjs` run [the page module](#the-page-module) with fakes injected through `create`; `browser.test.mjs` runs it in Chrome through slicc-shared-web's harness, on CI only (skipped without `CI`). The host tests run `host/` against fake tools on a temporary `PATH`, with the platform forced, so each branch is checked on any machine; only CI touches a real screen. `install.test.mjs` runs `install.sh`, and `install.ps1` when `pwsh` is on `PATH`, on a tarball packed from the tree. `repo.test.mjs` checks the workflow, the release config, the pinned devDependencies, what `npm pack` ships, and that [Options](#options) has a row for every option of macOS `screencapture`.
- `npm run test:windows`: on Windows, the host tests and `windows.test.mjs`, which installs with `install.ps1` under Windows PowerShell and `pwsh`, checks both launchers' arguments, exit codes and environment, and captures the real screen. CI runs it on `windows-latest`; elsewhere `windows.test.mjs` is skipped.
- `npm run test:unit`: the unit tests in the gitignored `test/unit/`, with coverage in `coverage/unit/lcov.info`. `npm run test:sh` runs the `test/unit/*.sh.mjs` ones, which trace `bin/` with `set -x` in the node kernel, into `coverage/sh/lcov.info`. The pre-commit hook wants 100% coverage of the changed lines of both and runs `diff-cover` through `uvx`, so install [uv](https://docs.astral.sh/uv/) once.

CI is `.github/workflows/ci.yml`, the only workflow, which runs [slicc-shared-web's pipeline](https://github.com/ai-ecoverse/slicc-shared-web#pipeline) at the devDependency's version: `npm run lint`, then `npm test`; on a pull request and in the merge queue, `npm run test:windows` on `windows-latest`; on a pull request, the Claude and Codex reviews. The merge queue requires `ci / integration` and `ci / review`. The workflow passes one secret, `AWS_BEARER_TOKEN_BEDROCK` for the reviews, rather than `secrets: inherit`. On a push to `main`, semantic-release, on the pipeline's Node 26.13 or later, releases and publishes to npm through trusted publishing, with provenance from `ci.yml`, and attaches the installers.

## License

Apache-2.0
