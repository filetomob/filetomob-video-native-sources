# Filetomob native playback library sources

Corresponding sources, modifications, licences and rebuilding materials for the native playback libraries used by **Video Player - Filetomob**.

## Download the complete source kit

Open [Releases](https://github.com/filetomob/filetomob-video-native-sources/releases). Download all **nine** assets named `Filetomob-Video-Native-Sources-and-Relinking.tar.gz.part001` through `.part009`, plus `Join-Source-Kit.py`, into one directory. The split files preserve the exact original archive bytes.

Run `python3 Join-Source-Kit.py` (Windows: `py -3 Join-Source-Kit.py` or `python Join-Source-Kit.py`). The helper uses only the Python 3 standard library, validates every part and the combined SHA-256, and creates `Filetomob-Video-Native-Sources-and-Relinking.tar.gz` without overwriting an existing output. Extract the combined archive; do not extract individual parts. `SHA256SUMS.parts.txt` and `PARTS-MANIFEST.json` provide per-part verification data.

The automatic GitHub source ZIP and tarball contain this documentation repository only, not the complete library kit.

Native profile: **3.7.8-ft1** (LibVLC SDK 3.7.8 / VLC 3.0.25).

- Archive size: **897,062,848 bytes**.
- SHA-256: `69382b9ab4470c1546a9e85a1f6706cdbb61ba335ca54072ea55d5eb235b936a`.
- JNI source revision: `0c32e70aff29b01a67f5c734f9f7fd72070bbe7b`.
- VLC source revision: `52e2d5497ad4a00e6ea5067a28ed47c5da160680`.

## Contents and rebuilding

The kit includes the modified LibVLC/JNI and VLC source trees, original contribution archives, documented patches, build instructions, copyright and licence notices, per-ABI audits and native relinking materials.

After extraction, read `source-kit-stage/SOURCE-KIT-README.txt` and `source-kit-stage/BUILD-PROFILE.md`. The source tree already contains the documented patches; do not apply them twice. Per-file checksums are provided in `source-kit-stage/SHA256SUMS`.

The documented toolchain is Linux x86_64, JDK 17 and Android NDK r27d (27.3.13750724). Consult the kit for prerequisites, build commands and ABI-specific settings. Original build paths in link maps are provenance, not required installation paths.

## Licences and scope

Each component retains its original copyright and licence notices. There is no blanket licence replacing upstream component licences. Upstream GPL source files may be present in the source tree even when excluded from the linked Android playback profile. Consult the included component, configuration and link audits for the selected build.

The corresponding materials concern the playback libraries. This repository and source kit do not include the proprietary Filetomob application or private signing credentials. Library modification and reverse engineering for debugging those modifications remain permitted as required by the applicable LGPL terms.

Filetomob is independent of VideoLAN and is not endorsed by VideoLAN.

## Upstream projects

- [LibVLC JNI](https://code.videolan.org/videolan/libvlcjni)
- [VLC](https://code.videolan.org/videolan/vlc)
- [AndroidX Media3](https://github.com/androidx/media/tree/1.11.1), Apache License 2.0; its upstream sources are separate from this native kit.
