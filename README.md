# pureflac-releases
# PureFLAC — Official Windows Releases

**PureFLAC** is a local-first, lossless and all-format desktop audio player for Windows 10 & 11 (64-bit), created and maintained by **Daksh Khinchi**.

This repository hosts official compiled Windows releases, checksums, and matching LGPL v2.1 FFmpeg build scripts and source archives.

## Key Features
- **Bit-Perfect WASAPI Exclusive Output:** Direct DAC hardware clock locking with automatic 32-bit Float Shared fallback.
- **64-Bit 16-Band Graphic EQ:** ISO peaking filters (25 Hz – 20 kHz, ±15 dB), Preamp, Bass/Treble tone shelves, Stereo X, L/R Balance, and a Soft-Knee Limiter.
- **Live 5-Stage Audio Signal Path:** Real-time inspection of source format, decoder buffer, sample clock, DSP bypass, and output device.
- **Word-by-Word Synced Lyrics:** Reads local `.lrc`/`.txt` sidecars, embedded audio tags, and optional LRCLIB lookup.
- **Broad Format Support:** FLAC, WAV, ALAC (`.m4a`), APE, WavPack (`.wv`), MP3, AAC, OGG Vorbis, and Opus.
- **Privacy First:** 100% offline local library (`%LocalAppData%\PureFLAC`) with zero ads, accounts, or telemetry.

## Latest Release (`v1.0.0`)
Download binaries from the [Releases](https://github.com/dakshkhinchi07-hash/pureflac-releases/releases/tag/v1.0.0) page:

- **Windows Installer (`PureFLAC-Setup-v1.0.0.exe` — 59 MB)**  
  SHA-256: `8B6405F0D38B53E9D037DE22FAF14848D1CBC59DF3175BAB33D0F9D49BEFA41B`  
  [VirusTotal Scan Report](https://www.virustotal.com/gui/file/8b6405f0d38b53e9d037de22faf14848d1cbc59df3175bab33d0f9d49befa41b)
- **Portable Archive (`PureFLAC-Portable-v1.0.0-win-x64.zip` — 80.2 MB)**  
  SHA-256: `1898EDDE01A809DB5F07F4366318BAB7BD5A43CEAF9AC0C1D019AD347023E027`

## Open-Source & LGPL v2.1 Compliance
PureFLAC uses the following third-party open-source software and does not claim ownership over them:
- **[FFmpeg](https://ffmpeg.org/) (`n7.1`, Audio-Only Build):** Licensed under the [GNU LGPL v2.1](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html) (compiled without `--enable-gpl` or `--enable-nonfree`). The exact matching FFmpeg source archive (`pureflac-ffmpeg-src-n7.1.tar.gz`) is hosted alongside the binaries on the [v1.0.0 Release](https://github.com/dakshkhinchi07-hash/pureflac-releases/releases/tag/v1.0.0) page, and the build workflow is in `.github/workflows/build-ffmpeg-audio-lgpl.yml`.
- **[TagLibSharp](https://github.com/mono/taglib-sharp):** Licensed under the GNU LGPL v2.1.
- **[NAudio](https://github.com/naudio/NAudio):** Licensed under the MIT License.
- **[SQLite](https://www.sqlite.org/copyright.html):** Public Domain.

## Contact & Support
- **Developer:** Daksh Khinchi  
- **Email:** dakshkhinchi07@gmail.com
