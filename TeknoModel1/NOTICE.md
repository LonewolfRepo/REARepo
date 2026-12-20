# Notice

Copyright (c) 2026 Nico Giansanti. All rights reserved.

## Project status

TeknoModel1 project-owned source is private and is not offered under an open-source
or other public license. All rights are reserved. No permission is granted to
use, copy, modify, publish, distribute, sublicense, or create derivative works
from project-owned material without separate written permission from the
applicable owner.

Third-party terms identified below apply only to their respective components.
They do not license TeknoModel1 as a whole or any project-owned material.

Game ROMs, firmware, disk images, keys, NVRAM, artwork, captures, and other
proprietary game or system media are not part of this repository.

## Incorporated third-party components

- LZ4 by Yann Collet under BSD-2-Clause, with its complete terms at
  third_party/lz4/LICENSE.
- ENet by Lee Salzman under MIT, with its complete terms at
  third_party/enet/LICENSE.
- SDL 3.4.10 for controller and force-feedback support under the zlib license.
  Any redistributed SDL copy must retain SDL's license.
- Khronos OpenXR headers and Windows loader under their upstream
  Apache-2.0/MIT terms, with retained materials under
  third_party/openxr/licenses.
- Vulkan-related third-party material under the terms retained at
  third_party/vulkan/LICENSE.txt.

No external emulator implementation is incorporated into TeknoModel1.

The desktop CRT presentation adapts TeknoViper's port of Timothy Lottes'
public-domain CRT-Lottes shader, including its scanline, bloom, curvature, and
shadow-mask defaults. Bezel artwork is user supplied and is not bundled.

## SDL3 local duration fix

The bundled SDL 3.4.10 includes the local Windows DirectInput duration fix in
`cmake/SDL3HapticDuration.cmake`. It preserves the infinite-effect sentinel
instead of multiplying it into a finite duration. This is a local modification,
not an unmodified upstream SDL release. SDL remains under its zlib license.
