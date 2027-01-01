# qmmp (Qt-based Multimedia Player)
This repostory tracks upstream [qmmp](https://sourceforge.net/projects/qmmp-dev/) and converts the history from SVN to Git.

> ⚠️ **You may be interested in:** a [fork of Qmmp with improvements to the media library](https://github.com/cacfd3a/qmmp-git/tree/feature/media-library). It adds Artist/Album filtering to the Media Library, and has better support for [Winamp/Webamp skins](https://skins.webamp.org/) (and behaviors closer to classic Winamp, such as snapping to other panels, etc.).
> 
> <a href="https://github.com/cacfd3a/qmmp-git/tree/feature/media-library"><img width="743" height="889" alt="qmmp media player with media library" src="https://github.com/user-attachments/assets/f85a13bf-d91e-4f1c-9d1c-d1a749403be6" /></a>

## SVN → Git mirror

**This repository is an automated conversion of the development history of Qmmp from SVN to Git. It is not the primary source of development for Qmmp.** 

This repository is an archive which tracks the [Qmmp source code](https://sourceforge.net/p/qmmp-dev/) hosted on SourceForge, but with the entire history converted from SVN revisions into Git commits. All real development happens upstream in the [SVN repository](https://sourceforge.net/p/qmmp-dev/code/). The sync script in this repository attempts to follow all [branches](https://github.com/prinsbert/qmmp-dev/branches) as closely as possible, where `trunk` is renamed to [`master`](https://github.com/prinsbert/qmmp-dev/tree/master).

<img width="548" height="430" alt="Main window of qmmp media player" src="https://github.com/user-attachments/assets/3791f614-364e-433d-a393-86ce7ac96329" />

### Mirror Status

| Field&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Value |
|:---|:---|
| Latest SVN revision | [`r13450`](https://github.com/cacfd3a/qmmp-git/commit/8ee8b7fadedab10627e0588e7ff28de7fe5566c8) |
| Last changed | 2027-01-01 21:22:09 UTC |
| Branches | [51](https://github.com/cacfd3a/qmmp-git/branches) |
| Tags (3) | [`qmmp-2.4.3`](https://github.com/cacfd3a/qmmp-git/releases/tag/qmmp-2.4.3) [`qmmp-2.4.2`](https://github.com/cacfd3a/qmmp-git/releases/tag/qmmp-2.4.2) [`qmmp-2.4.1`](https://github.com/cacfd3a/qmmp-git/releases/tag/qmmp-2.4.1) |
#### Recent commits (last 10)

| | Revision&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Date&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Message |
|---:|:---|:---|:---|
| → | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13450`](https://github.com/cacfd3a/qmmp-git/commit/8ee8b7fadedab10627e0588e7ff28de7fe5566c8) | 2027-01-01 21:15 | sndfile: fixed displaying genre |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13449`](https://github.com/cacfd3a/qmmp-git/commit/bd9b92cf395863b85a6592333240fb6cb72bb2e2) | 2027-01-01 21:12 | mpc: fixed possible buffer overflow |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13448`](https://github.com/cacfd3a/qmmp-git/commit/000516b41a516fd4353a129180e776a55275d6c0) | 2027-01-01 20:31 | aac: fixed possible division by zero |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13447`](https://github.com/cacfd3a/qmmp-git/commit/599f57046752fb6dbcca956f1f2b5fb4279b0710) | 2027-01-01 20:22 | wavpack: fixed cue tracks offset |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13446`](https://github.com/cacfd3a/qmmp-git/commit/96bced8cb6fa92165739bc4033022a1d18cde606) | 2027-01-01 20:12 | flac: added extra checks |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13445`](https://github.com/cacfd3a/qmmp-git/commit/3848100db69680f2e6e1ecaa9fef30b01a8eb7ed) | 2027-01-01 19:45 | gme: fixed track number checking |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13444`](https://github.com/cacfd3a/qmmp-git/commit/9c6ed4d7b6cca6ddddca47f03fc26ac580174dde) | 2027-01-01 19:29 | ffmpeg: fixed cover art reading |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13443`](https://github.com/cacfd3a/qmmp-git/commit/0675f014fda2d47c4fd450658514146568750413) | 2026-12-31 22:32 | fixed remaining data size calculation for CUE tracks |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13442`](https://github.com/cacfd3a/qmmp-git/commit/91918f9794b02bea3225ce96f0f20e724162fc47) | 2026-12-31 22:08 | flac: fixed multiple bugs |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13441`](https://github.com/cacfd3a/qmmp-git/commit/4a661c63c85afd82dd710da84fb97bdec3b4e92c) | 2026-12-31 20:12 | qtmultimedia: fixed float format |
## Description
Qmmp is an audio-player, written with the help of the Qt library. The user interface is similar to [Winamp](https://nl.wikipedia.org/wiki/Winamp) or [XMMS](https://nl.wikipedia.org/wiki/XMMS). Alternative user interfaces are available, for example by downloading `.wsz` files from the [Webamp Skin Museum](https://skins.webamp.org/).

<img width="588" height="570" alt="Main window of qmmp media player with playlist" src="https://github.com/user-attachments/assets/0f573009-2c4b-4136-9597-18e29c1e8f66" />

### Features
-    [MPEG1 layer 2/3](https://en.wikipedia.org/wiki/MP3)
-    [Ogg Vorbis](https://en.wikipedia.org/wiki/Vorbis)
-    [Ogg Opus](https://en.wikipedia.org/wiki/Opus_(audio_format))
-    [Native FLAC/Ogg FLAC](https://en.wikipedia.org/wiki/FLAC)
-    [Musepack](https://en.wikipedia.org/wiki/Musepack)
-    [WavPack](https://en.wikipedia.org/wiki/WavPack)
-    tracker modules ([MOD](https://en.wikipedia.org/wiki/MOD_(file_format)), [S3M](https://en.wikipedia.org/wiki/S3M), [Impulse Tracker](https://en.wikipedia.org/wiki/Impulse_Tracker) (.it), [XM](https://en.wikipedia.org/wiki/XM_(file_format)), etc.)
-    [ADTS AAC](https://en.wikipedia.org/wiki/Advanced_Audio_Coding)
-    [CD Audio](https://en.wikipedia.org/wiki/Compact_Disc_Digital_Audio)
-    [WMA](https://en.wikipedia.org/wiki/Windows_Media_Audio), [Monkey's Audio](https://en.wikipedia.org/wiki/Monkey%27s_Audio) and other formats provided by [FFmpeg](https://en.wikipedia.org/wiki/FFmpeg)
-    [PCM WAVE](https://en.wikipedia.org/wiki/Pulse-code_modulation) (.wav) and other formats provided by [libsndfile](https://en.wikipedia.org/wiki/Libsndfile) library
-    [MIDI](https://en.wikipedia.org/wiki/MIDI)
-    [SID](https://en.wikipedia.org/wiki/MOS_Technology_6581)
-    [Chiptune](https://en.wikipedia.org/wiki/Chiptune) formats (AY, GBS, GYM, HES, KSS, NSF, NSFE, SAP, SPC, VGM, VGZ, VTX)
-    [OSS4](https://en.wikipedia.org/wiki/Open_Sound_System) (FreeBSD)
-    [ALSA](https://en.wikipedia.org/wiki/Advanced_Linux_Sound_Architecture) (Linux)
-    [Pulse Audio](https://en.wikipedia.org/wiki/PulseAudio)
-    [JACK](https://en.wikipedia.org/wiki/JACK_Audio_Connection_Kit)
-    [WaveOut](https://en.wikipedia.org/wiki/Windows_legacy_audio_components#Multimedia_Extensions_(MME)) (Win32)
-    [DirectSound](https://en.wikipedia.org/wiki/DirectSound) (Win32)
-    [WASAPI](https://en.wikipedia.org/wiki/Technical_features_new_to_Windows_Vista#Audio_stack_architecture) (Win32)

<img width="849" height="590" alt="Main window of qmmp media player (alternative skin)" src="https://github.com/user-attachments/assets/6a58c3f4-8f05-48e0-a39b-555e5930065f" />

<img width="742" height="706" alt="Audio visualization" src="https://github.com/user-attachments/assets/9257186d-25ae-4ab1-b24c-b6542c79b2c6" />

