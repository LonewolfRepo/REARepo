# Notice

Copyright (c) 2026 Nico Giansanti. All rights reserved.

## Project status

TeknoModel2 project-owned source is private and is not offered under an open-source
or other public license. All rights are reserved. No permission is granted to
use, copy, modify, publish, distribute, sublicense, or create derivative works
from project-owned material without separate written permission from the
applicable owner.

Third-party terms identified below apply only to their respective components.
They do not license TeknoModel2 as a whole or any project-owned material.

Game ROMs, firmware, disk images, keys, NVRAM, artwork, captures, and other
proprietary game or system media are not part of this repository.

## Incorporated third-party components

- MB86233/MB86234 execution core: Olivier Galibert, BSD-3-Clause. Retained
  terms: licenses/third-party/MAME-MB86233-BSD-3-Clause.txt.
- MB86235/TGPx4 execution core: Angelo Salese, ElSemi, Ville Linde, and Matthew
  Daniels, BSD-3-Clause. Retained terms:
  licenses/third-party/MAME-MB86235-BSD-3-Clause.txt.
- Sega 315-5881 and 317-0229 protection components: Andreas Naive, Olivier
  Galibert, David Haywood, Samuel Neves, Peter Wilhelmsen, and Morten Shearman
  Kirkegaard, BSD-3-Clause. Retained terms:
  licenses/third-party/MAME-Model2-Protection-BSD-3-Clause.txt.
- Yamaha YMF292-F SCSP and effects DSP: ElSemi and R. Belmont,
  BSD-3-Clause. Retained terms:
  licenses/third-party/MAME-SCSP-BSD-3-Clause.txt.
- Sega Z80 Digital Sound Board behavior: R. Belmont and Olivier Galibert,
  BSD-3-Clause. Retained terms:
  licenses/third-party/MAME-DSBZ80-BSD-3-Clause.txt.
- Z80 native compiler (ported from TeknoBankP): its WZ/memptr rules, inactive
  for TeknoModel2's Z80 core, which keeps no WZ, are adapted from MAME's Z80
  by Juergen Buchmueller and Andrei I. Holub, BSD-3-Clause. Retained terms:
  licenses/third-party/MAME-Z80-BSD-3-Clause.txt.
- Model 2 texture filtering in the software renderer and Vulkan shader:
  adapted from MAME's model2rd.ipp and model2_v.cpp by R. Belmont,
  Olivier Galibert, ElSemi, Angelo Salese and Matthew Daniels, BSD-3-Clause.
  Retained terms: licenses/third-party/MAME-Model2-Filtering-BSD-3-Clause.txt.
- minimp3 MPEG Layer II decoder: lieff and contributors, CC0-1.0,
  pinned at ea99364f61c14656440e8d77e9c233ccf3124633. Unmodified header
  under third_party/minimp3; terms: licenses/third-party/MINIMP3-CC0.txt.
- Khronos OpenXR headers and Windows loader under their upstream
  Apache-2.0/MIT terms, with retained materials under
  third_party/openxr/licenses (packaged in licenses/openxr).
- JsonCpp, compiled into the OpenXR loader (openxr_loader.dll): Copyright
  (c) 2007-2010 Baptiste Lepilleur and The JsonCpp Authors, public domain
  where that is recognised and otherwise under the MIT License. Retained
  terms (OpenXR SDK 1.1.62, src/external/jsoncpp/LICENSE):
  third_party/openxr/licenses/jsoncpp-LICENSE, packaged as
  licenses/openxr/jsoncpp-LICENSE.

## BSD-3-Clause notices and terms

The following copyright notices apply to the incorporated BSD-3-Clause
components:

- MB86233/MB86234: Copyright Olivier Galibert.
- MB86235/TGPx4: Copyright Angelo Salese, ElSemi, Ville Linde, and Matthew
  Daniels.
- Sega 315-5881 and 317-0229 protection: Copyright Andreas Naive, Olivier
  Galibert, David Haywood, Samuel Neves, Peter Wilhelmsen, and Morten Shearman
  Kirkegaard.
- Yamaha YMF292-F SCSP and effects DSP: Copyright ElSemi and R. Belmont.
- Z80 WZ/memptr rules: Copyright Juergen Buchmueller, Andrei I. Holub and
  Andre I. Holub.

The applicable upstream notices identify their copyright holders without
stating a year; no year has been invented here.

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
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR
ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON
ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## SDL3

The optional host feedback backend uses the SDL 3.4.10 release
(https://github.com/libsdl-org/SDL/releases/tag/release-3.4.10), distributed
as SDL3.dll in the default Windows build. This is a locally modified build:
`cmake/SDL3LogitechFFB.cmake` adds G923 initialization, and
`cmake/SDL3HapticDuration.cmake` preserves infinite DirectInput effect durations.
These changes are not upstream SDL releases. SDL is not project-owned code.
The complete upstream LICENSE.txt follows:

Copyright (C) 1997-2026 Sam Lantinga <slouken@libsdl.org>

This software is provided 'as-is', without any express or implied
warranty. In no event will the authors be held liable for any damages
arising from the use of this software.

Permission is granted to anyone to use this software for any purpose,
including commercial applications, and to alter it and redistribute it
freely, subject to the following restrictions:

1. The origin of this software must not be misrepresented; you must not
   claim that you wrote the original software. If you use this software
   in a product, an acknowledgment in the product documentation would be
   appreciated but is not required.
2. Altered source versions must be plainly marked as such, and must not be
   misrepresented as being the original software.
3. This notice may not be removed or altered from any source distribution.

## TeknoViper host integration

The Windows output publisher, SDL device-management structure, gamepad
feedback filter, VR menu, PNG bezel decoder, CRT presentation, TPOnline transport,
VMProtect serial authorization, and LAN multicast
conventions were adapted from the owner's project-owned TeknoViper code
at the owner's request. These adapted portions retain the project-owned
status above. No TeknoViper game firmware or ROM material was incorporated.

## Room chat

The room chat codec and mailbox (`src/netplay/chat.*`) and its panel
(`src/host/netplay_chat_window.*`) were ported from the owner's
project-owned TeknoZR107, which took TeknoParrot Online's chat framing and
TeknoSTV's host integration of TeknoSS32's private chat UI. These portions
retain the project-owned status above; Model2 widens them to eight seats.

## CRT-Lottes

The CRT presentation shader adapts Timothy Lottes' public-domain CRT-Lottes
through TeknoViper. The original author and public-domain attribution are
retained in the shader source. No game artwork is included.

The built-in neutral bezel frame (`host::defaultBezel`, used by `--bezels`
when no PNG is found) reproduces TeknoZR107's project-made
`bezels/default.png`, which uses the neutral alpha edge treatment from
TeknoEagle commit `9217699`, `tests/host_window/bezel.py`. It is drawn in
code; no image file is shipped.

## LLVM (native recompiler)

The native compiler library statically links LLVM 23.1.5 and its ORC linker
to compile guest programs on the user's machine using the x86-64 or AArch64
back end. LLVM is distributed under the Apache License v2.0 with LLVM
Exceptions; the complete license is in `licenses/third-party/LLVM.txt`,
also included in release packages. No generated code or ROM-derived data is
distributed: native modules are created and cached locally.

## TPOnline dependencies

TPOnline statically links the same ENet 1.3.17 and LZ4 1.9.5 sources used by
TeknoViper. ENet is distributed under the MIT license and LZ4 under BSD-2-Clause.
The complete notices are in `licenses/third-party/ENET.txt` and
`licenses/third-party/LZ4.txt`, also included in release packages.
