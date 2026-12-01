wcap
====

Simple and efficient screen recording utility for Windows.

Get latest binary here: [wcap-x64.exe][] or [wcap-arm64.exe][]

**WARNING**: Windows Defender or other AV software might report false positive detection

Features
========

 * press <kbd>Ctrl + PrintScreen</kbd> to start recording current monitor (where mouse cursor currently is positioned)
 * press <kbd>Ctrl + Win + PrintScreen</kbd> to start recording currently active window
 * press <kbd>Ctrl + Shift + PrintScreen</kbd> to select & record fixed region on current monitor
 * press any of previous combinations to stop recording
 * right or double-click on tray icon to change settings
 * video encoded using [H264/AVC][], [H265/HEVC][] or [AV1][], with 10-bit support for HEVC and AV1
 * audio encoded using [AAC][] or [FLAC][]
 * for window capture record full window area (including title bar/borders) or just the client area
 * window capture can record **application local audio**, no other system/process audio included
 * options to exclude mouse cursor from capture, disable recording indication borders, or rounded window corners
 * can limit recording length in seconds or file size in MB's
 * can limit max width, height or framerate - captured frames will be automatically downscaled
 * when limiting max width/height - can perform **gamma correct resize**
 * optional **improved color conversion** - adjust output YUV values to better match brightness to original RGB input

Countdown
=========

When recording is started with a keyboard shortcut, a 3, 2, 1 countdown is shown centered over the area that will be
recorded (for region capture - after pressing ENTER). The countdown window is excluded from capture, so it never appears
in the video. Pressing any wcap shortcut during countdown cancels it. Countdown length can be changed with `Countdown=N`
(seconds, `0` disables it) in the `[wcap]` section of the .ini file next to the exe.

Command line (wcap-cli)
=======================

`build.cmd` also produces `wcap-cli-x64.exe`, a console version that records immediately (no countdown, no tray icon,
no hotkeys) and is meant for scripts & automation. It can run next to the tray version.

    wcap-cli list [--json] [--filter TEXT]          list monitors (with index) and capturable windows (with handle)
    wcap-cli record [target] [options]              record until --duration expires, Ctrl+C or "wcap-cli stop"
    wcap-cli stop                                   stop all running "wcap-cli record" processes
    wcap-cli signal NAME                            release a "record --start-on NAME" that is waiting
    wcap-cli snapshot [target] -o FILE.png          save a single frame as png
    wcap-cli diff A.mp4 [B.mp4] [--region R]...     frame to frame difference of clips, in numbers
    wcap-cli sheet CLIP.mp4... [--at T,T,...]       contact sheet png with frames at given times

    target:   --monitor N | --window 0xHANDLE | --window "title substring" | --region X,Y,W,H   (default: primary monitor)
              --crop X,Y,W,H     crop relative to top-left of the captured window (or monitor/region), stays valid if window moves
    options:  -o FILE.mp4, -d SECONDS, --fps N, --bitrate KBPS, --max-width N, --max-height N,
              --audio, --no-audio, --no-cursor, --no-border, --fragmented

Options for analysis & automation (`record`):

    --fps match | --vfr    only new frames: frames identical to the previous one are not written (variable framerate)
    --json                 result as one JSON object, with frames, unique_frames, duplicated, effective_fps, dropped
    --timestamps           writes CLIP.frames.json with capture time (QPC ticks + seconds) of every frame
    --measure-flicker      mean absolute difference between consecutive captured frames (uncompressed), whole frame
    --measure-region R     same for region X,Y,W,H of recorded frame, can be repeated
    --lossless             png sequence in NAME_frames folder instead of mp4 (no compression noise)
    --frames-dir DIR       png sequence in given folder; each file appears complete (written as .part, then renamed)
                           with --max-width/--max-height frames are downscaled on the GPU before readback
    --frames-jpeg Q        jpeg frames of quality Q (1..100) instead of png, with --frames-dir or --lossless
    --start-on SPEC        prepare everything, start capturing when SPEC fires: event:NAME (see "signal") or file:PATH
    --start-timeout SEC    stop waiting for --start-on after SEC seconds

Window state (minimized, covered, on other virtual desktop) is checked when recording a window and reported
as `warning:` lines on stderr (and in the `warnings` array of JSON output).

Examples:

    wcap-cli record --monitor 1 -d 10 -o demo.mp4
    wcap-cli record --window "Chrome" --no-audio -d 5 -o chrome.mp4
    wcap-cli record --region 100,100,1280,720 -o region.mp4     (then later: wcap-cli stop)
    wcap-cli record --window 0x20b0c --crop 8,40,1280,720 --vfr --json --measure-flicker -d 10 -o game.mp4
    wcap-cli diff before.mp4 after.mp4 --region 0,0,400,300
    wcap-cli sheet before.mp4 after.mp4 --at 0.6,3.0 -o compare.png

It prints `recording: PATH` when started and `saved: PATH` with file size when finished, exit code is 0 on success.
With `--json` the only thing on stdout is the final JSON object.
Other settings are read from `wcap-cli-x64.ini` next to the exe (same keys as the tray version).

Claude Code plugin
==================

This repo is also a [Claude Code](https://claude.com/claude-code) plugin marketplace. The `wcap` plugin adds skills
that teach Claude to record the screen with `wcap-cli` (`record-screen`) and to build & configure wcap (`setup-wcap`):

    /plugin marketplace add santimorenodi/wcap
    /plugin install wcap@wcap

The plugin only contains instructions; `wcap-cli-<arch>.exe` must be built (see `setup-wcap`) and be on `PATH`,
in `WCAP_CLI`, or in the repo folder.

Details
=======

wcap uses [Windows.Graphics.Capture][wgc] API available since **Windows 10 version 1903, May 2019 Update (19H1)** to capture
contents of window or whole monitor. Captured texture is submitted to Media Foundation to encode video to mp4 file with
hardware accelerated codec. Using capture from compositor and hardware accelerated encoder allows it to consume very
little CPU and memory.

You can choose in settings to capture only client area or full size of window - client area will not include title bar and
borders for standard windows style. Recorded video size is determined by initial window size.

By default hardware encoder is enabled, you can disable it in settings Make sure your GPU drivers are updated if something is
not working with hardware video encoding. Then video will be encoded using [Microsoft Media Foundation H264][MSMFH264]
software encoder. You might want to explicitly use software encoder on older GPU's as their hardware encoder quality is not great.

Audio is captured using [WASAPI loopback recording][] and encoded using [Microsoft Media Foundation AAC][MSMFAAC] encoder, or
undocumented Media Foundation FLAC encoder (it seems it always is present in Windows 10 and 11).

Recorded mp4 file can be set to use fragmented mp4 format in settings (only for H264 codec). Fragmented mp4 file does not
require "finalizing" it. Which means that in case application or GPU driver crashes or if you run out of disk space then
the partial mp4 file will be valid for playback. The disadvantage of fragmented mp4 file is that it is a bit larger than
normal mp4 format, and seeking is slower.

You can use settings dialog to restrict max resolution of video - captured image will be scaled down to keep aspect ratio
if you set any of max width/height settings to non-zero value. Similarly framerate of capture can be reduced to limit
maximum amount of frames per second. Setting it to zero will use compositor framerate which is typically monitor refresh
rate. Lower video framerate will give higher quality video for same bitrate and reduced GPU usage. If you notice too many
dropped frames during recording, try reducing video resolution and framerate.

Capture of mouse cursor can be disabled only when using Windows 10 version 2004, May 2020 Update (20H1) or newer.

On Windows 11 you can disable yellow recording borders, or rounded window corners. On Windows 11 24H2 version can enable secondary
window capture, when they intersect main window in window-only capture mode - for popups & tool windows like "Open File" dialog.

HEVC Software Encoding
======================

HEVC encoding in software (on CPU) will require installing HEVC Video Extensions from Windows Store. It will support only
8-bit encoding. You can get direct download to installer package without using Windows Store application with following steps:

1) open https://store.rg-adguard.net/
2) search `https://www.microsoft.com/store/productId/9n4wgh0z6vhq` for `Retail` channel
3) download & run .appxbundle package it gives you

Creating gif from mp4
=====================

If you want to create gif file out of recorded mp4 file, you can use following .bat file:

    ffmpeg.exe -hide_banner -nostdin -loglevel fatal -stats -y -i %1 -filter_complex "[0]fps=15,split[v0][v1];[v0]palettegen=stats_mode=full[p];[v1][p]paletteuse" %~n1.gif

Or to create new palette every frame for more colors, but larger file size:

    ffmpeg.exe -hide_banner -nostdin -loglevel fatal -stats -y -i %1 -filter_complex "[0]fps=15,split[v0][v1];[v0]palettegen=stats_mode=single[p];[v1][p]paletteuse=new=1" %~n1.gif

Put this line in `make_gif.bat` file, place [ffmpeg][] executable next to it and then simply drag & drop .mp4 file on top of it.
Change `fps=15` to desired gif fps (or remove to use original video fps). Check the [paletteuse][] filter arguments for
different dither methods.

Building
========

To build the binary from source code, have [Visual Studio][VS] installed, and simply run `build.cmd`.

Then run `install.cmd` to copy both exes to `%LOCALAPPDATA%\wcap`, start the tray app with Windows, add a Start menu
shortcut and set `WCAP_CLI` to the installed `wcap-cli`. Settings `.ini` files live next to the installed exes.

License
=======

This is free and unencumbered software released into the public domain.

Anyone is free to copy, modify, publish, use, compile, sell, or distribute this software, either in source code form or as
a compiled binary, for any purpose, commercial or non-commercial, and by any means.

[wcap-x64.exe]: https://raw.githubusercontent.com/wiki/mmozeiko/wcap/wcap-x64.exe
[wcap-arm64.exe]: https://raw.githubusercontent.com/wiki/mmozeiko/wcap/wcap-arm64.exe
[wgc]: https://blogs.windows.com/windowsdeveloper/2019/09/16/new-ways-to-do-screen-capture/
[MSMFH264]: https://docs.microsoft.com/en-us/windows/win32/medfound/h-264-video-encoder
[VS]: https://visualstudio.microsoft.com/vs/
[WASAPI loopback recording]: https://docs.microsoft.com/en-us/windows/win32/coreaudio/loopback-recording
[MSMFAAC]: https://docs.microsoft.com/en-us/windows/win32/medfound/aac-encoder
[ffmpeg]: https://ffmpeg.org/
[paletteuse]: https://ffmpeg.org/ffmpeg-filters.html#paletteuse
[H264/AVC]: https://en.wikipedia.org/wiki/Advanced_Video_Coding
[H265/HEVC]: https://en.wikipedia.org/wiki/High_Efficiency_Video_Coding
[AV1]: https://en.wikipedia.org/wiki/AV1
[AAC]: https://en.wikipedia.org/wiki/Advanced_Audio_Coding
[FLAC]: https://en.wikipedia.org/wiki/FLAC
