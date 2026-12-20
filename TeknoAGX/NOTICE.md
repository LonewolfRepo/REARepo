# TeknoAGX Notice

Copyright (c) 2026 Nico Giansanti. All rights reserved.

TeknoAGX and every Tekno-owned portion of this repository are private,
proprietary, unpublished software. TeknoAGX is not offered under an
open-source or other public license. No public permission is granted to use,
copy, modify, merge, publish, distribute, sublicense, sell, or create
derivative works from Tekno-owned code or assets.

Possession of a copy, access to this repository, or access to an internal
review package does not grant a license. Any use requires separate express
written authorization from Tekno.

## Third-party components

### Khronos Vulkan headers and loader import library

The Vulkan desktop presenter is compiled against the Vulkan C API declarations
and loader import library supplied by the separately installed Vulkan SDK. No
SDK tool, validation layer, or Vulkan loader DLL is bundled. The generated
Windows executable uses the system-installed Vulkan loader at runtime.

The build-time header identifies itself as:

> Copyright 2015-2026 The Khronos Group Inc.
>
> SPDX-License-Identifier: Apache-2.0 OR MIT

TeknoAGX elects the MIT option for these declarations:

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies
of the Software, and to permit persons to whom the Software is furnished to do
so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

This license applies only to the identified Vulkan declarations and loader
interface and does not license TeknoAGX as a whole. Builds also use the
separately installed Microsoft Windows SDK and Visual Studio toolchain.

### Khronos OpenXR API headers

The OpenXR Vulkan cabinet presenter incorporates the unmodified generated API
headers under `third_party/openxr/include/openxr/`. The application loads the
system or headset-vendor OpenXR loader dynamically; no OpenXR loader or vendor
runtime is bundled. The retained header notice is:

> Copyright 2017-2026 The Khronos Group Inc.
>
> SPDX-License-Identifier: Apache-2.0 OR MIT

TeknoAGX uses those declarations under the Apache License 2.0 option. The
complete license text is retained at
`third_party/openxr/licenses/LICENSE` and is installed in binary review
packages as `licenses/openxr/LICENSE`. This third-party license applies only
to the incorporated OpenXR API declarations and does not license TeknoAGX as
a whole.

Game ROMs, BIOS firmware, hard-disk images, CHDs, keys, NVRAM, artwork,
captures, manuals, and other copyrighted game or hardware media are not part
of TeknoAGX and must not be distributed with it.

### CRT-Lottes presentation

The CRT scanline, bloom, curvature and shadow-mask functions in
`src/host/shaders/presentation.comp` are adapted from TeknoViper's frontend
shader, which adapts Timothy Lottes' public-domain CRT-Lottes shader.
The original identifies itself as "PUBLIC DOMAIN" and permits use and modification:
https://github.com/libretro/glsl-shaders/blob/master/crt/shaders/crt-lottes.glsl
The TPUI shared-page reader, VR menu and startup licensing integration are
first-party ports from TeknoViper.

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
