# TeknoSS32 Notice

Copyright (c) 2026 Nico Giansanti. All rights reserved.
TeknoSS32 is private proprietary software.

Third-party copyright notices and license terms are provided in `licenses/`
and `third_party/` and apply to their respective components.

OpenXR-Headers: Copyright 2017-2026 The Khronos Group Inc. (Apache-2.0).

YMFM: Copyright (c) 2021, Aaron Giles (BSD-3-Clause).

Laserdisc A/V codec and player semantics (MAME `avhuff`, `vbiparse`,
`laserdsc`, `ldv4200hle`): Copyright Aaron Giles, Ryan Holtz (BSD-3-Clause).
See `licenses/third-party/LASERDISC-BSD-3-Clause.txt` and
`third_party/laserdisc-provenance.json`.

## LLVM (native V60 and Z80 recompilers)

`TeknoSS32Aot.dll` statically links LLVM 23.1.5 (X86 back end, ORC) to
compile the V60 and sound Z80 programs of the user's own ROM to native code
on the user's machine. LLVM is distributed under the Apache License v2.0 with LLVM
Exceptions; the complete license is in `licenses/third-party/LLVM.txt`,
also included in release packages. The DLL's module cache uses the bundled
LZ4 (BSD-2-Clause, `third_party/lz4/LICENSE`). No generated code or
ROM-derived data is distributed: native modules are created and cached
locally.

The Z80 native compiler is ported from TeknoModel2 (there from TeknoBankP).
Its WZ/memptr rules, inactive for this project's Z80 core, which keeps no
WZ, are adapted from MAME's Z80 by Juergen Buchmueller and Andrei I. Holub
(BSD-3-Clause; the upstream notices state no year). Retained terms:
`licenses/third-party/MAME-Z80-BSD-3-Clause.txt`.

## SDL3

The bundled SDL 3.4.10 has a local change for Logitech G923 wheel discovery on Windows.

Copyright (C) 1997-2026 Sam Lantinga <slouken@libsdl.org>

This software is provided 'as-is', without any express or implied
warranty.  In no event will the authors be held liable for any damages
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
