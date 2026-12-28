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
| Latest SVN revision | [`r13404`](https://github.com/cacfd3a/qmmp-git/commit/c789d477f8da6c0e7c5e4b3ec2f4cd2edac4601c) |
| Last changed | 2026-12-28 23:52:14 UTC |
| Branches | [51](https://github.com/cacfd3a/qmmp-git/branches) |
| Tags (3) | [`qmmp-2.4.3`](https://github.com/cacfd3a/qmmp-git/releases/tag/qmmp-2.4.3) [`qmmp-2.4.2`](https://github.com/cacfd3a/qmmp-git/releases/tag/qmmp-2.4.2) [`qmmp-2.4.1`](https://github.com/cacfd3a/qmmp-git/releases/tag/qmmp-2.4.1) |
#### Recent commits (last 10)

| | Revision&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Date&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Message |
|---:|:---|:---|:---|
| → | [`qmmp-2.4`](https://github.com/cacfd3a/qmmp-git/tree/qmmp-2.4)/[`r13404`](https://github.com/cacfd3a/qmmp-git/commit/c789d477f8da6c0e7c5e4b3ec2f4cd2edac4601c) | 2026-12-28 20:11 | fixed includes |
| | **[`master`](https://github.com/cacfd3a/qmmp-git/tree/master)**/[`r13403`](https://github.com/cacfd3a/qmmp-git/commit/b92409b8ac3a8d1bf7ca7834cfbbdb470d646779) | 2026-12-28 20:09 | fixed includes |
| | [`qmmp-2.4`](https://github.com/cacfd3a/qmmp-git/tree/qmmp-2.4)/[`r13402`](https://github.com/cacfd3a/qmmp-git/commit/ca0b0759a2707a34047211a66dc335cc52c08dcf) | 2026-12-28 20:08 | fixed error messages |
| | [`qmmp-2.4`](https://github.com/cacfd3a/qmmp-git/tree/qmmp-2.4)/[`r13401`](https://github.com/cacfd3a/qmmp-git/commit/1ac9fad44f1434f33369aa16c2c34e6658719c2c) | 2026-12-28 20:06 | http: refactoring |
| | [`qmmp-2.4`](https://github.com/cacfd3a/qmmp-git/tree/qmmp-2.4)/[`r13400`](https://github.com/cacfd3a/qmmp-git/commit/4b95d943a2ecf2b652dc44a5eb9ee64f4b8ace31) | 2026-12-28 20:00 | mpeg/mad: fixed song length calculation |
| | [`qmmp-2.4`](https://github.com/cacfd3a/qmmp-git/tree/qmmp-2.4)/[`r13399`](https://github.com/cacfd3a/qmmp-git/commit/c5cb0ddc1f44f30ad4b561009c51edafeec1c6e0) | 2026-12-28 19:59 | libqmmp: fixed some logic errors |
| | [`qmmp-2.4`](https://github.com/cacfd3a/qmmp-git/tree/qmmp-2.4)/[`r13398`](https://github.com/cacfd3a/qmmp-git/commit/fdac666ff87f7fe4f1dd67398d6264fe52e3f101) | 2026-12-28 19:58 | converter: skip files with zero duration |
| | [`qmmp-2.4`](https://github.com/cacfd3a/qmmp-git/tree/qmmp-2.4)/[`r13397`](https://github.com/cacfd3a/qmmp-git/commit/dd2f525b7afc87b3f347b22bcedacce54fd2d585) | 2026-12-28 19:57 | fixed possible UB in the cue parser |
| | [`qmmp-2.4`](https://github.com/cacfd3a/qmmp-git/tree/qmmp-2.4)/[`r13396`](https://github.com/cacfd3a/qmmp-git/commit/099c311e5ec417a4f4af794c5819a28ba5a44885) | 2026-12-28 19:56 | gme: fixed error handling |
| | [`qmmp-2.4`](https://github.com/cacfd3a/qmmp-git/tree/qmmp-2.4)/[`r13395`](https://github.com/cacfd3a/qmmp-git/commit/22139cb69cbb4fb9ffea5ffd0047ec097467b608) | 2026-12-28 19:55 | monotostereo: fixed multiple reallocations |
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

