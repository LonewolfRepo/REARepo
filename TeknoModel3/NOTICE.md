# Licensing and third-party notices

Copyright (c) 2026 Nico Giansanti. All rights reserved.

## Project status

TeknoModel3 project-owned source and project-owned modifications are private
proprietary software. They are not offered under an open-source or other public
license. All rights are reserved. No permission is granted to use, copy,
modify, publish, distribute, sublicense, or create derivative works from
project-owned material without separate written permission from its owner.

The third-party terms below apply only to the identified incorporated portions.
They do not license TeknoModel3 as a whole or any project-owned material.
This file is the complete user-facing licensing and attribution document for
the project; there is no separate public license for project-owned code.

Game ROMs, firmware, disk images, NVRAM, artwork, captures, and other
proprietary game or system media are not part of this repository.

## Incorporated BSD-3-Clause portions

The project incorporates portions of the following individually
BSD-3-Clause-licensed components:

- Yamaha YMF292-F SCSP and effects DSP, incorporated in
  `src/devices/scsp.{h,cpp}` and `src/devices/scsp_dsp.{h,cpp}`.
  Copyright ElSemi, R. Belmont.
- MPEG Layer II decoder, incorporated in
  `src/devices/mpeg_audio_decoder.{h,cpp}`.
  Copyright Olivier Galibert.
- Sega 315-5881 cipher and decompressor, incorporated in
  `src/devices/sega_315_5881.{h,cpp}`.
  Copyright Andreas Naive, Olivier Galibert, David Haywood.

The authoritative upstream source headers for these components do not state a
copyright year. No year has been invented here. The following complete
BSD-3-Clause terms apply separately to each of the incorporated portions and
its copyright notice above:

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
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR
ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON
ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## SDL3

The optional host feedback backend uses the SDL 3.4.10 release
(https://github.com/libsdl-org/SDL/releases/tag/release-3.4.10), distributed
as SDL3.dll in the default Windows build. SDL is not project-owned code.
The complete upstream LICENSE.txt follows:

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

## Khronos OpenXR

Optional VR (`--vr`) uses the unmodified Khronos OpenXR 1.1.62 headers
(`third_party/openxr/include`, compiled in) and the official Windows loader
`openxr_loader.dll` (`third_party/openxr/bin/win64`), distributed beside the
player and loaded only for VR sessions. Copyright The Khronos Group Inc. They
are not project-owned code and remain under their upstream Apache-2.0 (headers
and loader) and MIT terms. The complete retained license texts are in
`third_party/openxr/licenses` and are shipped as `licenses/openxr/LICENSE` and
`licenses/openxr/COPYING.adoc`.

## TeknoViper and TeknoModel2 VR integration

The OpenXR session, in-headset settings panel, controller aim projection and
VR calibration format were adapted from the owner's project-owned TeknoModel2
and TeknoViper code at the owner's request and retain the project-owned status
above.

## TeknoViper host integration

The Windows output publisher, SDL device-management structure and gamepad
feedback filter were adapted from the owner's project-owned TeknoViper code
at the owner's request. These adapted portions retain the project-owned
status above. No TeknoViper game firmware or ROM material was incorporated.

## SDL3 local duration fix

The bundled SDL 3.4.10 includes the local Windows DirectInput duration fix in
`cmake/SDL3HapticDuration.cmake`. It preserves the infinite-effect sentinel
instead of multiplying it into a finite duration. This is a local modification,
not an unmodified upstream SDL release. SDL remains under its zlib license.

## ENet

TPOnline peer traffic uses ENet, vendored unmodified from TeknoViper in
`third_party/enet` and statically linked. ENet is not project-owned code. The
complete upstream LICENSE follows (also shipped as `licenses/enet/LICENSE`):

Copyright (c) 2002-2020 Lee Salzman

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## LZ4

TPOnline packets are compressed with the LZ4 library, vendored unmodified from
TeknoViper in `third_party/lz4` and statically linked. LZ4 is not project-owned
code. The complete upstream LICENSE follows (also shipped as
`licenses/lz4/LICENSE`):

LZ4 Library
Copyright (c) 2011-2023, Yann Collet
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

* Redistributions of source code must retain the above copyright notice,
  this list of conditions and the following disclaimer.

* Redistributions in binary form must reproduce the above copyright notice,
  this list of conditions and the following disclaimer in the documentation
  and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.

## TeknoViper and TeknoModel2 networking

The TPOnline lobby client (`src/host/tp_online.*`) and the LAN multicast design
were adapted from the owner's project-owned TeknoViper and TeknoModel2 code at
the owner's request. These adapted portions retain the project-owned status
above.
