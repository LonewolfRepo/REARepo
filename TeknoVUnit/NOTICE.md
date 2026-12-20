# Notice

Copyright (c) 2026 Nico Giansanti. All rights reserved.

## Project status

TeknoVUnit project-owned source is private and is not offered under an open-source
or other public license. All rights are reserved. No permission is granted to
use, copy, modify, publish, distribute, sublicense, or create derivative works
from project-owned material without separate written permission from the
applicable owner.

Third-party terms identified below apply only to their respective components.
They do not license TeknoVUnit as a whole or any project-owned material.

Game ROMs, firmware, disk images, keys, NVRAM, artwork, captures, and other
proprietary game or system media are not part of this repository.

## Incorporated third-party components

- Standalone ADSP-21xx, TMS320C3x, and DCS components adapted from
  individually BSD-3-Clause MAME work by Aaron Giles.
- ADC0844 adaptation credited to Dirk Best under BSD-3-Clause.
- Khronos OpenXR headers under their upstream Apache-2.0/MIT terms, with the
  retained license at third_party/openxr/LICENSE.

## BSD-3-Clause notices and terms

The following copyright notices apply to the incorporated BSD-3-Clause
components:

- ADSP-21xx, TMS320C3x, and DCS: Copyright Aaron Giles.
- ADC0844: Copyright Dirk Best.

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

## Frontend components ported from TeknoViper

VPIN input, the VR menu, startup license gate, TPOnline transport,
force-feedback device handling, controller vibration filtering, Windows cabinet
output publishing and CRT-Lottes presentation were adapted from the sibling
TeknoViper project.
CRT-Lottes is based on Timothy Lottes' public-domain shader. The vendored
ENet and LZ4 sources match Viper's dependencies; their licenses are in
`third_party/enet/LICENSE` and `third_party/lz4/LICENSE` and ship in `licenses`.

SDL 3.4.10 is used for host wheel force feedback and controller rumble under
the zlib license. Its license is retained in `third_party/sdl3/LICENSE.txt`
and ships in `licenses/SDL3/LICENSE.txt` with SDL3.dll.

## SDL3 local duration fix

The bundled SDL 3.4.10 includes the local Windows DirectInput duration fix in
`cmake/SDL3HapticDuration.cmake`. It preserves the infinite-effect sentinel
instead of multiplying it into a finite duration. This is a local modification,
not an unmodified upstream SDL release. SDL remains under its zlib license.
