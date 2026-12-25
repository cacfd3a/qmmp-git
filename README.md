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
| Latest SVN revision | [`r13365`](https://github.com/cacfd3a/qmmp-git/commit/43268dbaa7ac0e6e4aa9b00128dbc00551c780ff) |
| Last changed | 2026-12-25 19:54:54 UTC |
| Branches | [51](https://github.com/cacfd3a/qmmp-git/branches) |
| Tags (3) | [`qmmp-2.4.3`](https://github.com/cacfd3a/qmmp-git/releases/tag/qmmp-2.4.3) [`qmmp-2.4.2`](https://github.com/cacfd3a/qmmp-git/releases/tag/qmmp-2.4.2) [`qmmp-2.4.1`](https://github.com/cacfd3a/qmmp-git/releases/tag/qmmp-2.4.1) |
#### Recent commits (last 10)

| | Revision&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Date&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Message |
|---:|:---|:---|:---|
| → | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13365`](https://github.com/cacfd3a/qmmp-git/commit/43268dbaa7ac0e6e4aa9b00128dbc00551c780ff) | 2026-12-25 19:48 | http: fixed possible out of buffer read |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13364`](https://github.com/cacfd3a/qmmp-git/commit/f7327ed6091d9810793c5cab07125c77ee4b9bab) | 2026-12-25 19:40 | converter: skip files with zero duration |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13363`](https://github.com/cacfd3a/qmmp-git/commit/495951c7134dfcddbd78326c9986a59f3ab80026) | 2026-12-25 19:32 | fixed possible UB in the cue parser |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13362`](https://github.com/cacfd3a/qmmp-git/commit/b840531085cbfdda3690182f910b03d1f027eb2c) | 2026-12-25 17:50 | alsa: fixed memory leaks |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13361`](https://github.com/cacfd3a/qmmp-git/commit/5b8ae1dee297bc97a27563bd68e999250c90b0a4) | 2026-12-25 17:25 | alsa: removed unused includes |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13360`](https://github.com/cacfd3a/qmmp-git/commit/805e9cc528a68beab757f2d72c1671755375b0d8) | 2026-12-22 18:26 | gme: fixed error handling |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13359`](https://github.com/cacfd3a/qmmp-git/commit/19297350f1d72ae80d05e5607d200607cd74521e) | 2026-12-22 17:54 | monotostereo: fixed multiple reallocations |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13358`](https://github.com/cacfd3a/qmmp-git/commit/db6f643b78165489a8830d03daf9462e33891ec6) | 2026-12-22 17:47 | libqmmp: fixed possible crash |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13357`](https://github.com/cacfd3a/qmmp-git/commit/8d8e0ea07142473afabad1800f1ad05c89884cab) | 2026-12-22 17:25 | gme: fixed possible double free |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13356`](https://github.com/cacfd3a/qmmp-git/commit/e7e40995100f911af4c7e7a5f09464b364f7e12f) | 2026-12-22 17:19 | ladspa: fixed possible infinite loop |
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

