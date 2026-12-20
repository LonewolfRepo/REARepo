# Notice

Copyright (c) 2026 Nico Giansanti. All rights reserved.

## Project status

TeknoCobra project-owned source is private and is not offered under an open-source
or other public license. All rights are reserved. No permission is granted to
use, copy, modify, publish, distribute, sublicense, or create derivative works
from project-owned material without separate written permission from the
applicable owner.

Third-party terms identified below apply only to their respective components.
They do not license TeknoCobra as a whole or any project-owned material.

Game ROMs, firmware, disk images, keys, NVRAM, artwork, captures, and other
proprietary game or system media are not part of this repository.

## Incorporated third-party components

Windows force feedback uses SDL 3.4.10 under the zlib license. Builds include
its license in `licenses/SDL3/LICENSE.txt` and the local G923 initialization
modification in `licenses/SDL3/SDL3LogitechFFB.cmake`. The modified runtime is
used by TeknoCobra; it is not an unmodified upstream SDL build.

The optional CRT presentation effect in `shaders/cobra_present.comp` adapts
TeknoViper's implementation of Timothy Lottes' public-domain CRT-Lottes shader,
retaining its scanline, bloom, curvature, and stretched VGA shadow-mask settings.
Original source: <https://github.com/libretro/glsl-shaders/blob/master/crt/shaders/crt-lottes.glsl>.

The following standalone adaptations from BSD-3-Clause MAME components are
incorporated:

- TMS57002 host loader: Olivier Galibert.
- Cobra machine/FIFO behavior and RF5C400: Ville Linde.
- K001604: David Haywood.
- M48T58: Aaron Giles and smf.
- GN676: Ville Linde and windyfairy.

The optional ahead-of-time compiler `TeknoCobraAot.dll` statically links
LLVM 23.1.5 (Core, Passes, X86 code generation, MC, Object and ORC JIT) under
the Apache License v2.0 with LLVM Exceptions. Builds include its license in
`licenses/LLVM/LICENSE.TXT`. LLVM is not linked into the emulator executable.
The DLL compiles game code locally from the user's own media; no generated
code, cache or game data is part of this repository or any package.

The build also incorporates xxHash v0.8.3 by Yann Collet under its BSD
2-Clause license.

## xxHash BSD 2-Clause notice and terms

Copyright (C) 2012-2023 Yann Collet

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
   this list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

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

## BSD-3-Clause notices and terms

The following copyright notices apply to the incorporated BSD-3-Clause
components:

- TMS57002: Copyright Olivier Galibert.
- Cobra machine/FIFO behavior and RF5C400: Copyright Ville Linde.
- K001604: Copyright David Haywood.
- M48T58: Copyright Aaron Giles and smf.
- GN676: Copyright Ville Linde and windyfairy.

The applicable upstream MAME headers identify their copyright holders without
stating a year; no year has been invented here.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.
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

## SDL3 local duration fix

The bundled SDL 3.4.10 includes the local Windows DirectInput duration fix in
`cmake/SDL3HapticDuration.cmake`. It preserves the infinite-effect sentinel
instead of multiplying it into a finite duration. This is a local modification,
not an unmodified upstream SDL release. SDL remains under its zlib license.
