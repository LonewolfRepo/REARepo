# Licensing and third-party notices

## Project status

TeknoNaomi project-owned source and project-owned modifications are private,
proprietary, unpublished software. They are not offered under an open-source
or other public license. No permission is granted to use, copy, modify,
publish, distribute, sublicense, or create derivative works from project-owned
material without separate written permission from its owner.

Copyright (c) 2026 Nico Giansanti. All rights reserved.

The third-party terms below apply only to the identified incorporated portions.
They do not license TeknoNaomi as a whole or any project-owned material.
This notice and the accompanying component license texts are the current
licensing and attribution documents; no archived document is needed to use
them. There is no separate public license for project-owned code.

Game ROMs, firmware, disk images, keys and NVRAM are supplied by the user and
are not included in the TeknoNaomi runtime distribution.

## Owner-authorized release integration

The PowerVR2 persistent Vulkan pipeline cache and material-key prewarming are
adapted with owner authorization from TeknoG4 commit `4d2d405`, supplied as
handover patch `c70b4d8a47ea083b9a67ce76a79ee4c658b611d3`. TeknoNaomi adds its own
bounded, checksummed device-specific file format and atomic Windows publication.
This project-owned integration remains proprietary under the terms above.

The bounded DEFLATE decoder's buffered Huffman lookup and bulk-copy improvements
are reused with owner authorization from TeknoG4 commit `56a2a7a`, supplied as
handover patch `8803acfe71fc77d73426a7e3ae5a095ba727dd44`. The decoder remains
project-owned proprietary code.

The SDL3 feedback implementation and cabinet TCP transport are independently
implemented for TeknoNaomi. TeknoModel3 and TeknoHornet were used to compare
their launcher, output protocol and device-selection contracts. No sibling
project-owned feedback backend or transport source was copied.

## SDL3

Windows builds ship SDL 3.4.10 as `SDL3.dll`, with its zlib license in
`licenses/SDL3/LICENSE.txt` (retained in `third_party/sdl3/LICENSE.txt`).
Upstream: https://github.com/libsdl-org/SDL/tree/release-3.4.10 .
SDL is copyright Sam Lantinga and the SDL contributors; it is not project-owned.
`cmake/NaomiSDL3.cmake` plainly marks its local Windows source modifications:
an optional DirectInput capabilities query for Logitech G923 Xbox/PC
046d:c26e (SDL issue 12947), and preservation of the DirectInput infinite
duration sentinel for all five affected haptic effect families. Effect creation
and start also reacquire lost exclusive background access and retry once;
DirectInput errors retain their HRESULT for diagnosis.

## Owner-authorized activation integration

The startup activation integration in `tools/vmprotect_license.{h,cpp}` is
adapted from the owner's TeknoS23 and TeknoModel3 projects. It remains
project-owned proprietary code under the project terms above.

Protected builds use the commercially licensed VMProtect SDK and build tool.
Those products remain subject to their vendor's license; this notice grants
no rights to them. Private protection/licensing profiles and the SDK development
DLL are not included in TeknoNaomi runtime packages.

## Incorporated BSD-3-Clause portions

The project incorporates portions of the following individually
BSD-3-Clause-licensed MAME components. The listed files contain standalone
TeknoNaomi integration and project-owned modifications as well as the
identified portions; MAME itself is not linked or bundled.

- Sega 315-5881 cipher and stream decompressor, incorporated through the
  owner's TeknoModel2 project in `src/devices/sega_315_5881.{h,cpp}`.
  Copyright Andreas Naive, Olivier Galibert, David Haywood, Samuel Neves,
  Peter Wilhelmsen, Morten Shearman Kirkegaard.
- X76F100 secure serial flash, in `src/devices/x76f100.{h,cpp}`.
  Copyright smf.
- Sega 315-6146 MIE device, in `src/platform/naomi/mie_device.{h,cpp}`.
  Copyright Olivier Galibert.
- Maple chained-frame scheduling and standard 315-6215 controller responses,
  in `src/platform/dreamcast/maple_controller.{h,cpp}` and
  `src/platform/dreamcast/standard_maple_controller.{h,cpp}`.
  Copyright Olivier Galibert.
- PowerVR2 parameter decoding and framebuffer formats, in
  `src/platform/dreamcast/powervr2.{h,cpp}`.
  Copyright Olivier Galibert.
- AICA RTC register behavior, in `src/platform/dreamcast/aica_rtc.{h,cpp}`.
  Copyright Angelo Salese.
- AICA voice-register layout, pitch and envelope timing, LFO and ADPCM data,
  key/loop behavior and effects DSP semantics, in
  `src/platform/dreamcast/aica.{h,cpp}`,
  `src/platform/dreamcast/aica_dsp.{h,cpp}` and
  `src/platform/dreamcast/aica_dsp_format.h`.
  Copyright ElSemi, Deunan Knute, R. Belmont. The upstream thanks-to credit
  to kingshriek is retained in the source.
- Sega 315-6154 bridge, in `src/platform/hikaru/sega_315_6154.{h,cpp}`.
  Copyright Samuele Zannoli.
- Atomiswave ROM-board cursor, word-decryption lookup data, raw PIO and DMA
  behavior, in `src/platform/naomi/naomi_media_board.{h,cpp}`.
  Copyright Olivier Galibert, Andreas Naive.
- Sega M4 stream cipher, in `src/devices/sega_m4_cipher.{h,cpp}`.
  Copyright Olivier Galibert, Andreas Naive.
- Sega M1 stream decompressor, in `src/devices/sega_m1_decoder.{h,cpp}`.
  Copyright Olivier Galibert.
- CD-ROM P/Q ECC reconstruction, in `src/media/chd_cd_ecc.{h,cpp}`.
  Copyright Aaron Giles, R. Belmont.
- Naomi security-PIC field layout and GD-ROM bootstrap-file selection, in
  `src/media/naomi_dimm_image.{h,cpp}`.
  Copyright Olivier Galibert.
- Hikaru board map and GPIO behavior, in
  `src/platform/hikaru/hikaru_mainboard.{h,cpp}`.
  Copyright MetalliC.
- Capcom Medalusion board map and Fujitsu MB86292 Orchid register and command
  layout, in `src/platform/medalusion/medalusion_mainboard.{h,cpp}` and
  `src/platform/medalusion/orchid_mb86292.{h,cpp}`.
  Copyright Angelo Salese.
- Sega 315-6194A host-register and RAM-bank layout, in
  `src/platform/naomi/m3_comm_board.{h,cpp}`.
  Copyright MetalliC.

The retained upstream notices for these components do not state copyright
years. No years have been added to those notices here. The complete
BSD-3-Clause terms below apply separately to each identified portion and its
copyright notice above:

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
   this list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.
3. Neither the name of the copyright holder nor the names of its contributors
   may be used to endorse or promote products derived from this software
   without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## SpeexDSP resampler

Host audio resampling statically links the standalone SpeexDSP 1.2.1 resampler
in `third_party/speex_resampler`, pinned to upstream commit
`1b28a0f61bc31162979e1f26f3981fc3637095c8`. The speech codec is not included.

Copyright (C) 2003, 2007-2008 Jean-Marc Valin.
Copyright (C) 2008 Thorvald Natvig.

These unmodified sources retain their BSD notices in their headers. Their
complete terms are retained in `third_party/speex_resampler/LICENSE.txt` and
distributed as `licenses/Speex-Resampler-LICENSE.txt`.

## ENet

TPOnline and netplay statically link ENet 1.3.17, vendored from the owner's
TeknoModel2 project in `third_party/enet`.

Copyright (c) 2002-2020 Lee Salzman.

ENet is third-party software under the MIT license. The complete upstream
notice and terms are retained in `third_party/enet/LICENSE` and distributed
as `licenses/ENet-LICENSE.txt`.

## LZ4

Network packet compression statically links LZ4 1.9.5, vendored from the owner's
TeknoModel2 project in `third_party/lz4`.

LZ4 Library. Copyright (c) 2011-2023, Yann Collet. All rights reserved.

LZ4 is third-party software under the BSD-2-Clause license. The complete
upstream notice and terms are retained in `third_party/lz4/LICENSE` and
distributed as `licenses/LZ4-LICENSE.txt`.

## Khronos OpenXR

Optional VR uses the unmodified OpenXR 1.1.62 headers in
`third_party/openxr/include/openxr` and the official 64-bit Windows loader
`third_party/openxr/bin/win64/openxr_loader.dll`. The headers are compiled in;
the loader is distributed beside `TeknoNaomi.exe` and loaded for VR sessions.
`OpenXR.Loader.nuspec` identifies the author and owner as Khronos Group and
offers `Apache-2.0 OR MIT`.

The headers state Copyright 2017-2026 The Khronos Group Inc. The loader's
version resource states Copyright (C) 2017-2026 The Khronos Group Inc. and
others. These files are not project-owned code.

TeknoNaomi uses these dual-licensed files under the MIT option below. The
upstream Apache-2.0 text and Khronos licensing explanation are also retained
unchanged at `third_party/openxr/licenses/LICENSE` and
`third_party/openxr/licenses/COPYING.adoc`, distributed as
`licenses/openxr/LICENSE` and `licenses/openxr/COPYING.adoc`. The package
metadata is distributed as `licenses/openxr/OpenXR.Loader.nuspec`.

MIT License

Copyright (c) 2017-2026 The Khronos Group Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Khronos Vulkan headers

The Vulkan backends compile against declarations from the installed Vulkan
SDK. The current Windows Release uses Vulkan 1.3.268 headers, whose notices
state Copyright 2014-2023 The Khronos Group Inc. for `vk_platform.h` and
Copyright 2015-2023 The Khronos Group Inc. for `vulkan.h`, `vulkan_core.h` and
`vulkan_win32.h`. These headers are licensed under Apache-2.0; they are not
project-owned code. The complete license text is retained in
`third_party/vulkan/LICENSE.txt` and distributed as
`licenses/Vulkan-Headers-LICENSE.txt`.

TeknoNaomi dynamically loads the Windows Vulkan loader supplied by the host
graphics stack. The SDK headers and system loader are not redistributed in
the binary package.

## CRT-Lottes

The optional window CRT effect (`--crt lottes`, `--crt lottes-downsample`)
adapts Timothy Lottes' "PUBLIC DOMAIN CRT STYLED SCAN-LINE SHADER" (scanlines,
bloom, curvature and the shadow mask), as carried by the owner's TeknoViper,
TeknoModel2 and TeknoModel3 projects. The original author dedicated the shader
to the public domain; no license applies, and the attribution is retained in
`tools/presentation/present-effects.comp` and the generated
`src/host/presentation_shaders.h`.

## Owner-authorized first-party reuse

The following integrations reuse project-owned code from the same owner's
projects, with the owner's authorization, and retain the project-owned status
above. Any incorporated third-party portions retain their separate terms.

- TeknoModel1: the callback-driven MC68EC000 core.
- TeknoModel2: bus foundations, the Z80 core, OpenXR session, VR menu, overlay
  text, LAN link and TPOnline client. The VR and TPOnline integrations also
  retain their first-party TeknoViper provenance.
- TeknoTZ: the in-game menu (originally from TeknoModel3), machine-state
  archive and save-state files, netplay, reliable UDP, controller modes and
  profiles, cabinet outputs, input movies, and rollback prediction and
  correction design. Its chat framing and composer originated in TeknoSS32.
- TeknoSS32: the standalone CHD bit-reader and Huffman, FLAC and LZMA codecs.
- TeknoModel3: the window presentation effects (output filters and their
  footprint-aware kernels, the CRT-Lottes integration and its native-grid
  resolve, bezel artwork, lightgun sights with autohide, WIC artwork loading;
  `src/host/presentation_effects.*`, `crosshair.*`, `presentation_artwork.*`,
  `vulkan_presenter_effects.inc`, `tools/presentation/*.comp`) and the P1/P2
  sight artwork (`crosshairs/P1.png`, `P2.png`). These retain their
  first-party TeknoViper and TeknoModel2 provenance. Premultiplied bezel
  sampling follows TeknoZeus. The CRT shader itself is public domain; see
  CRT-Lottes above.

The NetDIMM and VF.NET server are independent TeknoNaomi implementations and
retain the project-owned status above. Technical research and comparison
tools are documented separately from incorporated-component notices.
