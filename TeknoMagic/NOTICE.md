# Third-party notices

Copyright (c) 2026 Nico Giansanti. All rights reserved.

TeknoMagic contains code and hardware descriptions derived from individual
BSD-3-Clause-licensed files in MAME. The MAME source used for reference is
[MAME commit `98eecf09f820302ce01a7a6480c3ced8ca3f2caa`](https://github.com/mamedev/mame/commit/98eecf09f820302ce01a7a6480c3ced8ca3f2caa).
MAME as a complete program has a different license; the source files listed
below each carry a `license:BSD-3-Clause` header. No MAME executable or game
ROM content is included in TeknoMagic.

| MAME source file | Copyright holder named in its header | Use in TeknoMagic |
| --- | --- | --- |
| `src/mame/misc/magictg.cpp` | Philip Bennett | Board description, ROM declarations and checksums, device and memory-map reference. |
| `src/devices/video/voodoo.cpp`, `voodoo_render.cpp`, `voodoo.h` | Aaron Giles | Voodoo register behavior, tables, texture and pixel equations, rasterizer behavior used by the Voodoo implementation. |
| `src/devices/cpu/adsp2100/adsp2100.cpp`, `2100ops.hxx` | Aaron Giles | ADSP-21xx instruction engine and opcode bodies, adapted through the user-owned TeknoSTV implementation. |
| `src/devices/machine/gt64xxx.cpp`, `gt64xxx.h` | Aaron Giles, Ted Green | Galileo GT-64xxx register, interrupt, timer, and DMA behavior used as hardware reference. |

The Voodoo implementation also incorporates work from the user-owned
TeknoVegas project. The bounded ZIP/DEFLATE/hash implementation was adapted
from the user-owned TeknoModel1 project. This notice preserves the MAME
attribution for the portions ultimately derived from its BSD-3-Clause files.

The original 3dfx Glide 2.x source was consulted as a behavioral reference
for SST-1 SLI PCI BAR sharing and bus ownership. No Glide source code is
included or adapted. The reference is available at
<https://github.com/hatarch/glide2x> under its separate 3dfx GLIDE Source
Code General Public License.

The optional OpenXR host path bundles Khronos OpenXR API headers and the
Windows loader in `third_party/openxr`. Those components are distributed under
the Apache-2.0 OR MIT terms identified in the Khronos `COPYING.adoc`; the
original notice and Apache license are retained in
`third_party/openxr/licenses/` and copied into binary packages under
`licenses/`. OpenXR trademarks remain with their owners.

## BSD 3-Clause License

Copyright Philip Bennett

Copyright Aaron Giles

Copyright Aaron Giles, Ted Green

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

1. Redistributions of source code must retain the above copyright
   notice, this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright
   notice, this list of conditions and the following disclaimer in the
   documentation and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its
   contributors may be used to endorse or promote products derived from
   this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS
IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED
TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A
PARTICULAR PURPOSE ARE DISCLAIMED.  IN NO EVENT SHALL THE COPYRIGHT
HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED
TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF
LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
