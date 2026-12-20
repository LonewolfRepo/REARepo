# Notice

Copyright (c) 2026 Nico Giansanti. All rights reserved.

## Project status

TeknoS21 project-owned source is private and is not offered under an open-source
or other public license. All rights are reserved. No permission is granted to
use, copy, modify, publish, distribute, sublicense, or create derivative works
from project-owned material without separate written permission from the
applicable owner.

Third-party terms identified below apply only to their respective components.
They do not license TeknoS21 as a whole or any project-owned material.

Game ROMs, firmware, disk images, keys, NVRAM, artwork, captures, and other
proprietary game or system media are not part of this repository.

## Incorporated third-party components

- System 21 bitmap, DSP, renderer, and C355 sprite adaptations from
  BSD-3-Clause MAME work credited to Phil Stroffolino, Naibo, David Haywood,
  Bryan McPhail, and Angelo Salese.
- C140 audio credited to R. Belmont and the TMS320C2x disassembler credited
  to Tony La Porta, from BSD-3-Clause MAME components.
- MC6809 by elmerucr under MIT, with its license at
  third_party/mc6809/LICENSE.
- Aaron Giles's ymfm core under BSD-3-Clause, with its license at
  third_party/ymfm/LICENSE.
- Khronos OpenXR headers under their upstream Apache-2.0/MIT terms, with the
  retained license at third_party/openxr/licenses/LICENSE.

- ENet (Lee Salzman), under MIT; retained at third_party/enet/LICENSE.
- LZ4 (Yann Collet), under BSD-2-Clause; retained at third_party/lz4/LICENSE.
- CRT-Lottes (Timothy Lottes), public domain, adapted through TeknoViper's
  presentation shader. TPUI input, VR menu, and VMProtect startup integration
  are adapted from TeknoViper; the compute presentation and native C139 TPOnline
  adapter are based on the Viper-derived TeknoS22 implementations.

## BSD-3-Clause notices and terms

The following copyright notices apply to the incorporated BSD-3-Clause
components:

- System 21 driver, bitmap, DSP, and renderer: Copyright Phil Stroffolino,
  Naibo, and David Haywood.
- C355 sprite generator: Copyright David Haywood, Phil Stroffolino, and Bryan
  McPhail.
- C148 interrupt controller: Copyright Angelo Salese.
- C140 audio: Copyright R. Belmont.
- TMS320C2x disassembler: Copyright Tony La Porta.
- ymfm: Copyright (c) 2021, Aaron Giles.

The applicable upstream MAME headers identify their copyright holders without
stating a year; no year has been invented here. The year shown for ymfm is
present in its upstream license.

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
