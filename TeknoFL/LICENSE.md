# Licensing and third-party notices

## Project status

TeknoFL project-owned source and project-owned modifications are private,
proprietary, unpublished software. They are not offered under an open-source
or other public license. No permission is granted to use, copy, modify,
publish, distribute, sublicense, or create derivative works from project-owned
material without separate written permission from its owner.

Copyright (c) 2026 Nico Giansanti. All rights reserved.

Everything in this repository that is not identified below as a third-party
portion is project-owned. The third-party terms below apply only to the
identified incorporated portions. They do not license TeknoFL as a whole or
any project-owned material. This notice and the accompanying component license
texts in `licenses/` are the current licensing and attribution documents.
There is no separate public license for project-owned code.

Game ROMs, firmware (including the Namco C75 internal ROM), NVRAM images,
artwork and captures are supplied by the user and are not included in this
repository or in the TeknoFL runtime distribution. TeknoFL does not download,
synthesize or redistribute game media.

No GPL or LGPL code is incorporated or statically linked. MAME is used only
through its individually BSD-3-Clause-licensed files listed below.

## Incorporated BSD-3-Clause portions

The project incorporates portions of the following individually
BSD-3-Clause-licensed MAME components (https://github.com/mamedev/mame). The
listed files contain standalone TeknoFL integration and project-owned
modifications as well as the identified portions; MAME itself is not linked or
bundled.

- Namco System FL driver: memory map, interrupt sources and timing, C75
  wiring, input ports and ROM set definitions, in
  `src/machine/namcofl_machine.{h,cpp}` and `src/machine/game_catalog.{h,cpp}`.
  From `namco/namcofl.cpp`. Copyright R. Belmont, ElSemi.
- Intel 80960KA/KB instruction semantics, in `src/cpu/i960/i960.cpp` and the
  generated `src/cpu/i960/i960_ops.inc`. From `cpu/i960/i960.cpp`. Copyright
  Farfetch'd, R. Belmont. The development-only `tools/re/i960dis.py` reads the
  mnemonic tables of `cpu/i960/i960dis.cpp` (same holders) at run time; they
  are not distributed.
- Namco C116 palette, clipping window and raster IRQ registers, in
  `src/video/fl_video.{h,cpp}`. From `namco/namco_c116.cpp`. Copyright Alex W.
  Jackson.
- Namco C123 tilemaps and Namco C169 ROZ layers, including the per-scanline
  System FL road mode, in `src/video/fl_video.{h,cpp}` and
  `src/video/fl_renderer.{h,cpp}`. From `namco/namco_c123tmap.cpp` and
  `namco/namco_c169roz.cpp`. Copyright David Haywood, Phil Stroffolino.
- Namco C355 zooming sprites and the System FL sprite mix rule, in
  `src/video/fl_video.{h,cpp}` and `src/video/fl_renderer.{h,cpp}`. From
  `shared/namco_c355spr.cpp`. Copyright David Haywood, Phil Stroffolino,
  Bryan McPhail.
- Namco C352 PCM synthesis, in `src/audio/c352.{h,cpp}`. From
  `sound/c352.cpp`. Copyright R. Belmont, superctr. The upstream credit to
  cync and the hoot development team is retained in the source.
- Mitsubishi M37710 instruction and peripheral behavior, in `src/cpu/m37710`
  and `src/devices/m37710_peripherals.{h,cpp}`. From `cpu/m37710/m37710.cpp`.
  Copyright R. Belmont, Karl Stenerud.
- Namco C75 (M37702) internal ROM manifest, in `src/machine/game_catalog.cpp`.
  From `namco/namcomcu.cpp`. Copyright Alex W. Jackson.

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

## ENet

TPOnline statically links ENet 1.3.17, vendored in `third_party/enet`.

Copyright (c) 2002-2020 Lee Salzman.

ENet is third-party software under the MIT license. The complete upstream
notice and terms are retained in `third_party/enet/LICENSE` and distributed
as `licenses/ENet-LICENSE.txt`.

## LZ4

TPOnline packet compression statically links LZ4 1.9.5, vendored in
`third_party/lz4`.

LZ4 Library. Copyright (c) 2011-2023, Yann Collet. All rights reserved.

LZ4 is third-party software under the BSD-2-Clause license. The complete
upstream notice and terms are retained in `third_party/lz4/LICENSE` and
distributed as `licenses/LZ4-LICENSE.txt`.

## Khronos OpenXR

Optional VR (`--vr`) uses the unmodified OpenXR 1.1.62 headers in
`third_party/openxr/include/openxr` and the official 64-bit Windows loader
`third_party/openxr/bin/win64/openxr_loader.dll`. The headers are compiled in;
the loader is distributed beside `TeknoFL.exe` and loaded for VR sessions.
`OpenXR.Loader.nuspec` identifies the author and owner as Khronos Group and
offers `Apache-2.0 OR MIT`.

The headers state Copyright 2017-2026 The Khronos Group Inc. The loader and
its common utilities retain Copyright (c) 2017-2026 The Khronos Group Inc.,
Copyright (c) 2017-2019 Valve Corporation, Copyright (c) 2017-2019 LunarG,
Inc. and Copyright (c) 2019 Collabora, Ltd. These files are not project-owned
code.

TeknoFL uses these dual-licensed files under the MIT option below. The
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

## JsonCpp in the OpenXR loader

The OpenXR loader incorporates JsonCpp 1.9.6 for runtime and API-layer
manifests. Copyright (c) 2007-2010 Baptiste Lepilleur and The JsonCpp
Authors. JsonCpp is third-party software under the MIT license; its complete
terms are distributed as `licenses/JsonCpp-LICENSE.txt`.

## Khronos Vulkan headers

The Vulkan presenter compiles against declarations from the installed Vulkan
SDK (built with SDK 1.4.357), whose headers state Copyright 2015-2026 The
Khronos Group Inc. and are licensed under Apache-2.0. They are not
project-owned code.

TeknoFL dynamically loads the Windows Vulkan loader supplied by the host
graphics stack; without it, the GDI fallback presents the same frames. The SDK
headers and system loader are not redistributed in the binary package.

## CRT-Lottes

The optional window CRT effect (`--crt lottes`, `--crt lottes-downsample`)
adapts Timothy Lottes' "PUBLIC DOMAIN CRT STYLED SCAN-LINE SHADER" (scanlines,
bloom, curvature and the shadow mask). The original author dedicated the
shader to the public domain; no license applies, and the attribution is
retained in `src/gpu/vulkan/shaders/presentation.comp`.

## VMProtect

Protected builds use the commercially licensed VMProtect SDK and build tool.
Those products remain subject to their vendor's license; this notice grants
no rights to them. The private licensing data and the SDK development DLL
are not included in this repository or in TeknoFL runtime packages; the
application profile in `protectprofiles/` holds protection options only and
no keys. `ReleaseNoVMP` builds contain none of them.

## Microsoft Windows SDK

Windows builds link the system libraries supplied with the Windows SDK
(Winsock, WASAPI, WIC, GDI, Winmm). These are platform components used under
the Windows SDK license and are not redistributed.
