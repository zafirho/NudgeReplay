# Third-party notices

## FFmpeg

NudgeReplay ships `ffmpeg.exe`, a build of **FFmpeg** (https://ffmpeg.org) configured with
`--enable-gpl` and linked with **x264** (https://www.videolan.org/developers/x264.html) and
**zlib**. This binary is licensed under the **GNU General Public License, version 3**
(full text in `GPL-3.0.txt`).

- Exact version, packages and configure options: `FFMPEG_BUILD_INFO.txt` (next to `ffmpeg.exe`)
  and [`ffmpeg/configure-flags.txt`](ffmpeg/configure-flags.txt).
- Corresponding source code: every release on https://github.com/zafirho/NudgeReplay/releases
  includes the FFmpeg source of the exact version used (`FFmpeg-<version>-source.tar.gz`) and
  the x264 source package (`*.src.tar.zst`). zlib comes from the MSYS2 package listed in
  `FFMPEG_BUILD_INFO.txt` (https://packages.msys2.org). On request the author will also
  provide a copy of the corresponding source code.

NudgeReplay runs `ffmpeg.exe` as a separate program.

## MSN Webcam Recorder

Thanks to Ramiro Polla, author of MSN Webcam Recorder, the program that created these files.

## Rust crates

NudgeReplay is built with egui/eframe, image, rfd, dirs, memchr, md-5, chrono and their
dependencies, distributed under the MIT, Apache-2.0 and similar permissive licenses. The full
list with every license text is in `THIRD_PARTY_LICENSES.txt`.

## Fonts

On Windows the interface uses the system font Segoe UI, which is not redistributed.
