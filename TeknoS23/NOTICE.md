# Notice

Copyright (c) 2026 Nico Giansanti. All rights reserved.

## Project status

TeknoS23 project-owned source is private and is not offered under an open-source
or other public license. All rights are reserved. No permission is granted to
use, copy, modify, publish, distribute, sublicense, or create derivative works
from project-owned material without separate written permission from the
applicable owner.

Third-party terms identified below apply only to their respective components.
They do not license TeknoS23 as a whole or any project-owned material.

Game ROMs, firmware, disk images, keys, NVRAM, artwork, captures, and other
proprietary game or system media are not part of this repository.

## Incorporated third-party components

- SH-2 components credited to Juergen Buchmueller and R. Belmont.
- MD8412B and VPX-3220A components credited to Ryan Holtz and R. Belmont.
- C352 audio credited to R. Belmont and superctr.
- MB87078 audio credited to Fabio Priuli, Philip Bennett, and hap.

The applicable copyright notices and BSD-3-Clause terms are reproduced below;
the source headers retain them as well.

## BSD-3-Clause notices and terms

The following copyright notices apply to the incorporated BSD-3-Clause
components:

- SH-2: Copyright Juergen Buchmueller and R. Belmont.
- SH-2 instruction generators: Copyright David Haywood (MAME BSD-3-Clause,
  via TeknoSTV). The project-owned x64 emitter and executable storage retain
  TeknoSTV contributor attribution. Sources, revision and hashes are recorded
  in docs/SH2-REUSE.json.
- MD8412B: Copyright Ryan Holtz.
- VPX-3220A: Copyright Ryan Holtz and R. Belmont.
- C352: Copyright R. Belmont and superctr. The retained upstream source also
  credits additional code by cync and the hoot development team.
- MB87078: Copyright Fabio Priuli, Philip Bennett, and hap.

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


Presentation and TPUI integration adapt TeknoViper, via the shared TeknoS22 host.
CRT-Lottes is Timothy Lottes' public-domain shader (see src/video/shaders/presentation.comp).
ENet is MIT licensed; its notice is in third_party/enet/LICENSE.
LZ4 is BSD 2-Clause; its notice is in third_party/lz4/LICENSE.
OpenXR loader and headers retain their notices in third_party/openxr/licenses.
Cabinet input mappings follow MAME's BSD-3-Clause namcos23.cpp by R. Belmont,
Ryan Holtz, Phil Stroffolino and Olivier Galibert.

## SDL3

The optional steering-feedback backend uses the SDL 3.4.10 release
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


The SDL device layer and gamepad feedback filter are
adapted from the owner's project-owned TeknoModel2/TeknoViper code at the
owner's request and retain that project-owned status.
