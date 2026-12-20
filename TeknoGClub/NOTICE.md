# Notice

Copyright (c) 2026 Nico Giansanti. All rights reserved.

## Project status

TeknoGClub project-owned source is private and is not offered under an open-source
or other public license. All rights are reserved. No permission is granted to
use, copy, modify, publish, distribute, sublicense, or create derivative works
from project-owned material without separate written permission from the
applicable owner.

Third-party terms identified below apply only to their respective components.
They do not license TeknoGClub as a whole or any project-owned material.

Game ROMs, firmware, disk images, keys, NVRAM, artwork, captures, and other
proprietary game or system media are not part of this repository.

## Incorporated third-party components

The following standalone adaptations from BSD-3-Clause MAME components are
incorporated:

- K001005, K001006, and K001604: David Haywood.
- K033906 and K056230: Fabio Priuli.
- K056800, RF5C400, and KonPPC: Ville Linde.
- Khronos OpenXR headers under their upstream Apache-2.0/MIT terms, with
  retained materials under third_party/openxr/licenses.
- SDL 3.4.10, dynamically linked for feedback and the standalone helper,
  under its zlib license; see [licenses/SDL3.txt](licenses/SDL3.txt).

## BSD-3-Clause notices and terms

The following copyright notices apply to the incorporated BSD-3-Clause
components:

- K001005, K001006, and K001604: Copyright David Haywood.
- K033906 and K056230: Copyright Fabio Priuli.
- K056800, RF5C400, and KonPPC: Copyright Ville Linde.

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
# TeknoViper frontend components

TPUI input, custom sights, the VR menu, TPOnline transport and launch licensing
were adapted from the sibling TeknoViper repository. CRT-Lottes derives from
Timothy Lottes' public-domain shader, retaining the attribution in the source.
ENet and LZ4 retain their upstream licenses under `third_party/enet/LICENSE`
and `third_party/lz4/LICENSE`.

## SDL3 local duration fix

The bundled SDL 3.4.10 includes the local Windows DirectInput duration fix in
`cmake/SDL3HapticDuration.cmake`. It preserves the infinite-effect sentinel
instead of multiplying it into a finite duration. This is a local modification,
not an unmodified upstream SDL release. SDL remains under its zlib license.
