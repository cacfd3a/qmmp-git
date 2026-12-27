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
| Latest SVN revision | [`r13377`](https://github.com/cacfd3a/qmmp-git/commit/f386137f88dfec4b6a2849ac1af0cb6c60f33ab7) |
| Last changed | 2026-12-27 18:54:44 UTC |
| Branches | [51](https://github.com/cacfd3a/qmmp-git/branches) |
| Tags (3) | [`qmmp-2.4.3`](https://github.com/cacfd3a/qmmp-git/releases/tag/qmmp-2.4.3) [`qmmp-2.4.2`](https://github.com/cacfd3a/qmmp-git/releases/tag/qmmp-2.4.2) [`qmmp-2.4.1`](https://github.com/cacfd3a/qmmp-git/releases/tag/qmmp-2.4.1) |
#### Recent commits (last 10)

| | Revision&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Date&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Message |
|---:|:---|:---|:---|
| → | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13377`](https://github.com/cacfd3a/qmmp-git/commit/f386137f88dfec4b6a2849ac1af0cb6c60f33ab7) | 2026-12-27 10:14 | fixed error messages |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13376`](https://github.com/cacfd3a/qmmp-git/commit/e7724034134a1238da8989fad77af28445539f96) | 2026-12-26 21:20 | fixed 2 clang-tidy warnings |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13375`](https://github.com/cacfd3a/qmmp-git/commit/58b13a97bde43332b243bf49ae15ad4ee80bf571) | 2026-12-26 21:16 | ChannelConverter: fixed possible memory leak |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13374`](https://github.com/cacfd3a/qmmp-git/commit/d6317692a0ef056b4b89d367007cfe9b3dbec9fe) | 2026-12-26 20:51 | http: fixed memory leak |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13373`](https://github.com/cacfd3a/qmmp-git/commit/2439c83720cf6a172efa3ffea553c5538a0433fc) | 2026-12-26 20:14 | http: added reference counter for curl_global_init/curl_global_cleanup |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13372`](https://github.com/cacfd3a/qmmp-git/commit/d256dc040574d95ecc01044ae66c349cdcd7d8c8) | 2026-12-26 19:55 | http: refactoring |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13371`](https://github.com/cacfd3a/qmmp-git/commit/084c39f560ec03a45a8675d3f3175db4bd3bbfa5) | 2026-12-26 19:09 | srconverter: latest API support |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13370`](https://github.com/cacfd3a/qmmp-git/commit/955e4377f98dbabf69e2768386d1a15c39f79d82) | 2026-12-25 21:40 | optimization |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13369`](https://github.com/cacfd3a/qmmp-git/commit/578f0a5f0e537801995c92ed30163f102ffee988) | 2026-12-25 21:05 | http: improved ICY metadata handling |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13368`](https://github.com/cacfd3a/qmmp-git/commit/109b262a27d5df29d993131981f44b2cde9df163) | 2026-12-25 20:59 | mpeg/mad: fixed song length calculation |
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

