# TeknoTZero licenses and notices

TeknoTZero is distributed as a closed-source product. Project-owned private
material is not offered under a public license; all rights are reserved unless
separately granted by its owner. This notice grants no rights to game ROMs,
firmware, disk images, keys, NVRAM, artwork or other game media.

Third-party terms apply only to their respective components and do not license
the product as a whole. Source files explicitly marked BSD-3-Clause retain that
license, including their identified project contributions. These existing grants
are not revoked or replaced by the private-product notice above.

The following copyright notices and the full dependency terms in `licenses/`
must accompany binary distributions. VMProtect is a separately licensed build
tool/SDK; its SDK, credentials and private licensing profile are not distributed.

## Incorporated BSD-3-Clause material

The following copyright holders apply to the retained components. The BSD terms
below apply to this material; source headers retain the individual notices.

| Component | Copyright holders |
|---|---|
| Type Zero board, graphics, game/media data and input definitions | Copyright (c) Ville Linde |
| ATA storage behavior | Copyright (c) smf |
| TLCS-900/H execution | Copyright (c) Wilbert Pol |
| TMP95C063 peripherals | Copyright (c) Wilbert Pol; Felipe Sanches |
| PowerPC 603e execution, MMU and recompilation | Copyright (c) Aaron Giles; R. Belmont |
| CHD, Huffman and FLAC-wrapper behavior | Copyright (c) Aaron Giles |
| Rendering contracts and Vulkan adaptations | Copyright (c) Aaron Giles; Vas Crabb |
| DirectInput, Raw Input and Win32 input adaptations | Copyright (c) Aaron Giles; Brad Hughes; Vas Crabb |
| XInput and hybrid joystick adaptations | Copyright (c) Brad Hughes; Vas Crabb |
| Reference shader behavior | Copyright (c) Ryan Holtz; W. M. Martinez |
| Contributions in files marked BSD-3-Clause | Copyright (c) 2026 TPZero contributors |

The inherited notices above do not specify years; none have been invented here.

## Other components

Full terms are supplied in the following files, relative to this notice's
repository or distribution root. Do not remove these files from a binary package.

| Component | Copyright / terms | Full notice files |
|---|---|---|
| AsmJit | Petr Kobalicek; zlib license | `licenses/ASMJIT.txt` |
| zlib | Jean-loup Gailly and Mark Adler; zlib license | `licenses/ZLIB.txt` |
| libFLAC decoder | Josh Coalson and Xiph.Org Foundation; BSD-3-Clause | `licenses/FLAC-Xiph.txt` |
| ENet | Lee Salzman; MIT | `licenses/enet.txt` |
| LZ4 | Yann Collet; BSD-2-Clause | `licenses/lz4.txt` |
| DirectX Shader Compiler (Vulkan SPIR-V compiler) | Microsoft, University of Illinois and listed contributors; NCSA/MIT and incorporated notices | `licenses/DXC-LICENSE.txt`, `licenses/DXC-ThirdPartyNotices.txt`, `licenses/DXC-MIT.txt`, `licenses/DXC-LLVM.txt` |
| SPIR-V compiler dependencies | Khronos Group and listed contributors; MIT/Apache-2.0 | `licenses/SPIRV-Headers.txt`, `licenses/SPIRV-Tools.txt` |
| Vulkan headers | Copyright 2014-2025 The Khronos Group Inc.; Apache-2.0 | `licenses/SPIRV-Tools.txt` (Apache-2.0 terms) |
| OpenXR headers and loader | Copyright (c) 2017-2026 The Khronos Group Inc.; Apache-2.0 OR MIT | `licenses/openxr/LICENSE`, `licenses/openxr/COPYING.adoc` |
| JsonCpp in the OpenXR loader | Baptiste Lepilleur and The JsonCpp Authors; public domain / MIT | `licenses/openxr/JsonCpp-LICENSE.txt` |
| SDL 3.4.10 (SDL3.dll, force feedback) | Copyright (C) 1997-2026 Sam Lantinga; zlib license. Locally modified: Logitech G923 Xbox/PC (046d:c26e) DirectInput initialization workaround and preserved infinite DirectInput effect durations | `licenses/SDL3.txt` |

In the source tree, OpenXR notices live in `third_party/openxr/licenses/` and
are installed into `licenses/openxr/`. The OpenXR COPYING document is Copyright
(c) 2020-2026 The Khronos Group Inc., reproduced unmodified from OpenXR SDK 1.1.62
under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).

The LZMA SDK decoder by Igor Pavlov, libFLAC's MD5 implementation by Colin Plumb
(with changes by Ian Jackson and Josh Coalson), and CRT-Lottes by Timothy Lottes
are public domain. The selected build uses the LZMA SDK decoder, not liblzma.

The DXC full source notice also describes build/test-only software; that section
does not identify code linked into this emulator. The DXIL validator is not
distributed or used by the Vulkan renderer.

## BSD-3-Clause terms

BSD 3-Clause License

Copyright (c) 2026 TPZero contributors
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
   this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its
   contributors may be used to endorse or promote products derived from
   this software without specific prior written permission.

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
