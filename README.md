# slicc-capture

![Sliccy, a felt ice-cream cone, photographs a browser window in a bow tie with an old plate camera](https://raw.githubusercontent.com/ai-ecoverse/slicc-capture/main/docs/hero.webp)

Screenshots and screen recordings for SLICC, with the options of macOS's `screencapture(1)`. In SLICC, `screencapture` asks you to pick a screen, window or tab in Chrome's picker. It then saves a PNG, JPEG or WebP, copies the image to the clipboard (`-c`), shows it to the agent inline (`-P`), or records a WebM or MP4 video (`-v`, `-V`).

`sccapture` is the same command under a name that works everywhere. In SLICC it is `screencapture`. On macOS, Linux and Windows it hands off to the platform's own screenshot tool (see [On a host](#on-a-host)), and it never shadows the host's own `screencapture`.

## Why it exists

In SLICC, an agent's commands run in a [slicc-kernel](https://github.com/ai-ecoverse/slicc-kernel) worker, which can't see the screen. Only the page can capture it, and only after you click. So the command asks seven's page over the kernel's `/dev/embedder`. [slicc-bios](https://github.com/ai-ecoverse/slicc-bios) shows a prompt and Chrome's picker, and this package's [page module](#the-page-module) takes the frame or records the video. On a host, the same command line works without a browser, so a script or a skill can use one command everywhere.

## Install

In SLICC:

```sh
pnpm add -g @ai-ecoverse/slicc-capture
```

This puts `screencapture` and `sccapture` in `/usr/bin`. They need slicc-kernel 1.153.0 or later, and an older kernel refuses to run them, with exit 126.

On macOS or Linux:

```sh
curl -fsSL https://get.sliccy.ai/slicc-capture | sh
```

On Windows, in PowerShell:

```powershell
irm https://get.sliccy.ai/slicc-capture.ps1 | iex
```

The installer puts `sccapture` in `~/.local/bin`, or on Windows in a directory it adds to your `PATH`. It uses Node 24 or later, and downloads Node from nodejs.org if your `PATH` has none. [The installer](#the-installer) lists its options.

With npm and Node 24 or later, run `npm install -g @ai-ecoverse/slicc-capture`, or run it once with `npx -p @ai-ecoverse/slicc-capture sccapture shot.png`.

## Commands

```
usage: screencapture [-acdgimorvwxACPW] [-t format] [-T seconds] [-R x,y,w,h] [-D display] [-J style] [-V seconds] [-G id] [file | -]
```

The options you'll use most:

| you type | you get |
| --- | --- |
| `screencapture shot.png` | a PNG; `.jpg`, `.jpeg` and `.webp` give JPEG or WebP, and so does `-t` |
| `screencapture -c` | the image on the clipboard |
| `screencapture -P` | the image inline for the agent |
| `screencapture -T 3 -R 0,0,800,600 shot.png` | a crop of the frame, 3 seconds after you pick |
| `screencapture -v talk.webm` | a recording, until you stop sharing or press ^C |
| `screencapture -V 10 talk.mp4` | a 10 second recording |
| `screencapture -V 10 -g talk.webm` | the same, with the microphone (`-A` adds the shared sound) |
| `screencapture - \| upload` | the capture on standard output; refused when stdout is a terminal |

`--clipboard` is `-c` and `--view` is `-P`. `--help`, `--version` and [`--upgrade`](#--upgrade) do what they say. [Options](#options) has every option, per platform.

### In SLICC

`screencapture` shows a prompt, `screencapture wants to capture your screen`, with **Choose…** and **Cancel**. **Choose…** opens Chrome's picker, where you pick a screen, a window or a tab. The command saves the capture and prints `captured <n> KB to <file>` (or `to clipboard`). It replaces an existing file only once the capture has arrived.

- **`-P`:** prints a line `<img:<path>>`, which [slicc-agent](https://github.com/ai-ecoverse/slicc-agent#use) 7.7.0 or later replaces with the image in the tool result. Without a file, the image goes to a new file in `$TMPDIR` (or `/tmp`), which is left there for the agent.
- **Videos:** WebM or MP4, by the extension or `-t` (a `.mov` is an MP4). A recording stops after `-V` seconds, on **Stop sharing**, or on ^C, and keeps what was recorded. `-A`, `-g` and `-G` need `-v`; the microphone needs the page's permission.
- **Hints:** `-m`, `-D`, `-w`, `-W` and `-J window` ask the picker to offer a screen or a window first, but you still pick.
- **Exit codes:** 1 when the capture fails, with SLICC's or the browser's reason on stderr when there is one (you cancelled, the surface is protected, the picker timed out after 5 minutes, or what you shared sent no picture). 2 for a usage error or an option SLICC doesn't support. `128 + n` when a signal arrives before anything was captured.

### Options

On macOS, `sccapture` passes every option to `screencapture`. Elsewhere, "no-op" means accepted and ignored, and "no" means `not supported`, exit 2, before anything is captured.

| option | what | SLICC | Linux `sccapture` | Windows `sccapture` |
| --- | --- | --- | --- | --- |
| `-a` | no attached windows | no-op | no-op | no-op |
| `-A` | system audio | the shared audio | the PulseAudio monitor | no |
| `-b` | the Touch Bar | no | no | no |
| `-B <bundleid>` | open in that app | no | no | no |
| `-c` | to the clipboard | yes | `wl-copy` or `xclip` | yes |
| `-C` | include the cursor | asks for it | most tools | yes |
| `-d` | errors as dialogs | no-op | no-op | no-op |
| `-D <display>` | that display | a hint | no | yes |
| `-g` | default microphone | yes | yes | no |
| `-G <id>` | that audio input | that microphone | that PulseAudio source | that DirectShow device |
| `-i` | interactive selection | no-op | yes | no |
| `-J <style>` | start mode | `window` and `video` | yes | no |
| `-k` | show clicks | no | no | no |
| `-l <windowid>` | that window | no | with `import` or `ffmpeg` | no |
| `-m` | main monitor | a hint | no | yes |
| `-M` | to Mail | no | no | no |
| `-o` | no shadow | no-op | no-op | no-op |
| `-p` | default settings | no | no | no |
| `-P` | open in Preview | inline for the agent | `xdg-open` | `Invoke-Item` |
| `-r` | no dpi metadata | no-op | no-op | no-op |
| `-R <x,y,w,h>` | that rectangle | crops; not with `-v` | most tools | yes |
| `-s` | mouse selection | no: use `-R` | yes | no |
| `-S` | screen in window mode | no | no | no |
| `-t <format>` | the file format | `png`, `jpg`, `webp`; with `-v`, `webm`, `mkv`, `mp4`, `mov` | `png`, `jpg`; with `-v`, `mp4`, `mov`, `mkv`, `webm` | `png`, `jpg`, `bmp`, `gif`, `tiff`; with `-v`, `mp4`, `mov`, `mkv`, `webm` |
| `-T <seconds>` | delay | after the picker | yes | yes |
| `-u` | show the UI after | no | no | no |
| `-U` | the toolbar | no | no | no |
| `-v` | record a video | yes | `wf-recorder` or `ffmpeg` | `ffmpeg.exe` |
| `-V <seconds>` | record that long | yes | yes | yes |
| `-w` | window selection | a hint | yes | no |
| `-W` | start in window mode | a hint | yes | no |
| `-x` | no sounds | no-op | no-op | no-op |

SLICC, Linux and Windows take one file, and macOS one per screen. `-` is standard output everywhere.

## On a host

On a host, only `sccapture` is installed. It is a small Node script that runs the platform's own tool, with a fixed list of arguments and no shell. It uses the first tool on your `PATH` that supports every option you gave:

| platform | screenshots | recordings (`-v`, `-V`) | clipboard (`-c`) |
| --- | --- | --- | --- |
| macOS | `screencapture`, with your options passed through | `screencapture -v` | `screencapture -c` |
| Linux, Wayland | `grim` (with `slurp` to select), else `gnome-screenshot` | `wf-recorder` | `wl-copy`, else `xclip` |
| Linux, X11 | `gnome-screenshot`, else ImageMagick `import`, else `scrot` | `ffmpeg` | `xclip` |
| Windows | PowerShell | `ffmpeg.exe` | PowerShell |

- **Missing tools:** `sccapture` names the tools it tried and exits 1. Under Wayland, `grim` needs a wlroots compositor, such as sway or Hyprland, so install `gnome-screenshot` on GNOME.
- **Output:** success prints nothing, as with `screencapture`. A recording without `-V` runs until ^C and is still finalized.
- **Windows:** in PowerShell, quote the rectangle: `sccapture -R '0,0,800,600' shot.png`. Unquoted, PowerShell passes `0,0,800,600` as four arguments. `cmd.exe` needs no quotes. Captures on scaled displays come out at full resolution.
- **Other Unix systems** are treated as Linux.

## `--upgrade`

`sccapture --upgrade` installs the latest release over the current one, in the same place. It then prints `sccapture: 1.2.0 → 1.3.0`, or `sccapture: already up to date (1.3.0)`. If you installed with npm, it prints the `npm install -g` command to run instead. In SLICC, it prints the `pnpm add -g` command to run. `--version` prints the version.

## The installer

`install.sh` and `install.ps1` are shared with slicc-open, slicc-audio and slicc-man. [slicc-open's README](https://github.com/ai-ecoverse/slicc-open#the-installer) explains how they work. Each release attaches the installers, the package tarball and a `SHA256SUMS` file.

| `install.sh` | `install.ps1` | |
| --- | --- | --- |
| `--version VERSION` | `-Version VERSION` | the release to install (default: the latest) |
| `--dir DIR` | `-Dir DIR` | where the launchers go (default: `~/.local/bin`; on Windows `%LOCALAPPDATA%\slicc-capture\bin`) |
| `--help` | `-Help` | print the usage |

A failed install leaves the version you had in place. On Windows, you get two launchers, `sccapture.ps1` and `sccapture.cmd`. If PowerShell's execution policy blocks `.ps1` files, the installer points you to `sccapture.cmd`. It never changes the policy itself.

## The page module

`@ai-ecoverse/slicc-capture/page` is the page side of the capture, which seven's page registers through slicc-bios. A page of your own that embeds slicc-kernel can register it too:

```js
import capture from '@ai-ecoverse/slicc-capture/page';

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

- **What it is:** a plain ES module (`page/index.mjs`), with no build step and no dependencies.
- **What it answers:** `capture.screen` for `screencapture`, and `capture.camera` and `capture.devices` for [slicc-media](https://github.com/ai-ecoverse/slicc-media)'s `media`.
- **Access is yours to give:** the module never calls `getDisplayMedia` or `getUserMedia` itself. It uses the `display` and `userMedia` functions you pass in, so your page decides what to prompt for and what to refuse.
- **Cleanup:** it stops every track when a request ends, fails or is cancelled.
- **Tests:** `create({ … })` builds the same `{ kinds, handle }` on browser APIs you inject.

## What you can rely on

- **Nothing is captured without you.** In SLICC, every capture starts with a prompt and Chrome's picker. slicc-bios keeps seven's own tab out of the picker and refuses the sites it protects. The microphone and the camera need the page's permission, and a capture asks only for the devices you named.
- **The capture goes only where you send it:** to the file, the clipboard or standard output. With `-P`, it also goes into a file that the agent reads with your permissions. The agent doesn't show images from runs that a guest started.
- **On a host, nothing is run through a shell.** Tools get a fixed list of arguments. File names and option values reach PowerShell as data, never as code.
- **Downloads are verified.** The installer checks the release tarball against `SHA256SUMS`, and checks a downloaded Node against nodejs.org's checksums. It installs per user, without admin rights.
- **Compatibility:** SLICC needs slicc-kernel 1.153.0 or later. `-P` needs slicc-agent 7.7.0 or later. Hosts need Node 24 or later, which the installer can download for you.

## Development

```sh
npm install
npm run lint
npm test
npm run test:unit
```

- **Behaviour:** the integration tests in `test/integration/` specify it. They run the SLICC commands on slicc-kernel's Node entry, the page module with fake browser APIs, and `host/` against fake tools on `PATH`. Only CI touches a real screen, in Chrome and on `windows-latest` (`npm run test:windows`).
- **Unit tests:** they live in the gitignored `test/unit/`. The pre-commit hook wants 100% coverage of changed lines, and it needs [uv](https://docs.astral.sh/uv/).
- **CI:** `.github/workflows/ci.yml` runs [slicc-shared-web's pipeline](https://github.com/ai-ecoverse/slicc-shared-web#pipeline), with lint, the tests and AI reviews.
- **Releases:** semantic-release publishes them from `main`.

## License

Apache-2.0
