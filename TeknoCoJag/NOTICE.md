# Notice

## Project status

TeknoCoJag project-owned source is private and is not offered under an open-source or
other public license. No permission is granted to use, copy, modify, publish,
distribute, sublicense, or create derivative works from project-owned material without
separate written permission from its owner.

Copyright (c) 2026 Nico Giansanti. All rights reserved.

Third-party terms identified below apply only to their respective components. They do
not license TeknoCoJag as a whole or any project-owned material.

Game ROMs, CHDs, firmware, NVRAM, save states, captures, and other proprietary game or
system media are not part of this repository.

## Copy protection

The protected TeknoCoJag release uses the commercially licensed VMProtect SDK
and build tool. The vendor's license governs both products. The build uses an
externally supplied SDK, protection profile, and private licensing data.

## Incorporated third-party components

- Khronos Vulkan headers under Apache-2.0, with the complete terms at
  `third_party/vulkan/LICENSE.txt`.
- Khronos OpenXR headers under Apache-2.0 and the Khronos Windows x64 OpenXR loader
  under MIT. The loader includes JsonCpp under MIT. The copyright notices and terms
  are in `third_party/openxr/licenses` and ship in `THIRD_PARTY_LICENSES`.
- ENet by Lee Salzman under MIT, with its complete terms at `third_party/enet/LICENSE`.
- LZ4 by Yann Collet under BSD-2-Clause, with its complete terms at
  `third_party/lz4/LICENSE`.

## Incorporated BSD-3-Clause sources

These files derive from MAME sources and retain BSD-3-Clause with their upstream
copyright notices. The upstream notices state no year except where one is shown.

- Motorola 68020 interpreter and cycle table (`src/cpu/m68020/m68020.cpp`,
  `src/cpu/m68020/m68020.h`, `src/cpu/m68020/m68020_cycle_patterns.inc`):
  Copyright Karl Stenerud.
- MIPS R3000A/R3041 interpreter (`src/cpu/r3000/r3000.cpp`, `src/cpu/r3000/r3000.h`):
  Copyright 2003-2017 smf.
- Atari Jaguar GPU/DSP interpreter, blitter, JERRY, object processor and colour
  conversion (`src/cpu/jaguar_risc/jaguar_risc.cpp`, `src/cpu/jaguar_risc/jaguar_risc.h`,
  `src/devices/blitter.cpp`, `src/devices/blitter.h`, `src/devices/jerry.cpp`,
  `src/devices/jerry.h`, `src/devices/object_processor.cpp`,
  `src/devices/object_processor.h`, `src/host/software_renderer.cpp`,
  `src/host/software_renderer.h`): Copyright Aaron Giles.

### BSD 3-Clause License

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
