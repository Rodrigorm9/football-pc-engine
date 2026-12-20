# Football PC Engine V0.1 — experimental local profile

Base: GameNative v1.4.2, commit 5e5103b20d92ba77490221592fa3bbcdd0bc09a7. Keep upstream licensing and notices.

This patch only applies defaults on creation of a custom-game container whose imported root folder includes pes2010.exe. It does not bundle, modify, select, or download any proprietary game file. Use a legitimate installed PC copy.

Baseline: 720p/60 fps cap, DXVK async disabled, FIFO presentation, 2 GiB virtual VRAM, TU_DEBUG=sysmem, FEX compatibility preset, microphone off, 90 ms PulseAudio or GN audio in Bionic.

These are hypotheses for testing, not verified fixes. Maintain an unchanged upstream baseline for A/B tests. First measure gameplay for 10 minutes; compare sound, frame pacing, crashes and visual artifacts; only then increase to 1080p. Do not overwrite existing containers.

Build target: modern ARM64 debug on JDK 17 / Android SDK 36 / NDK 27.3.13750724 / CMake 3.22.1.
Package ID is intentionally unchanged for first isolated compatibility test because runtime native libraries use hardcoded app paths. Do not install over a production GameNative copy. Build is not yet validated.

Build instructions: retrieve the pinned upstream source from https://github.com/utkarshdalal/GameNative/tree/v1.4.2, verify the commit, apply football-pc-engine.patch, initialize the leveldb and snappy submodules, and follow .github/workflows/build.yml. This project is independent, unofficial, and distributed under the GPLv3. Upstream notices are retained. The experimental APK is debug-signed, not a production release. No game files are distributed.
