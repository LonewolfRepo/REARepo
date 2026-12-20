# Notice

Copyright (c) 2026 Nico Giansanti. All rights reserved.

## Project status

TeknoHornet project-owned source is private and is not offered under an open-source
or other public license. All rights are reserved. No permission is granted to
use, copy, modify, publish, distribute, sublicense, or create derivative works
from project-owned material without separate written permission from the
applicable owner.

Third-party terms identified below apply only to their respective components.
They do not license TeknoHornet as a whole or any project-owned material.

Game ROMs, firmware, disk images, keys, NVRAM, artwork, captures, and other
proprietary game or system media are not part of this repository.

## Incorporated third-party components

The following standalone adaptations from BSD-3-Clause MAME components are
incorporated:

- RF5C400, K056800, and KonPPC: Ville Linde.
- ADC12138, DS2401, and X76F041: smf.
- GN676: Ville Linde and windyfairy.
- EEPROM93C46: Aaron Giles.
- K001604: David Haywood.
- K033906: Fabio Priuli.
- K037122: Fabio Priuli, Acho A. Tang, and R. Belmont.
- M48T58: Aaron Giles and smf.
- Konami JVS host: Olivier Galibert and windyfairy.

## BSD-3-Clause notices and terms

The following copyright notices apply to the incorporated BSD-3-Clause
components:

- RF5C400, K056800, and KonPPC: Copyright Ville Linde.
- ADC12138, DS2401, and X76F041: Copyright smf.
- GN676: Copyright Ville Linde and windyfairy.
- EEPROM93C46: Copyright Aaron Giles.
- K001604: Copyright David Haywood.
- K033906: Copyright Fabio Priuli.
- K037122: Copyright Fabio Priuli, Acho A. Tang, and R. Belmont.
- M48T58: Copyright Aaron Giles and smf.
- Konami JVS host: Copyright Olivier Galibert and windyfairy.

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


## SDL3 haptic output

SDL3 provides Windows haptic device output under the zlib license.
Release packages include `bin/licenses/SDL3/LICENSE.txt`.

## TPUI integration dependencies

The shared input page, canvas protocol, startup licensing and direct TPOnline
transport are adapted from the project-owned TeknoViper implementation.
The cabinet output publisher, haptic helper/backend, and controller vibration
filter also follow the project-owned TeknoViper implementation.
The CRT-Lottes presentation code follows TeknoViper's shader implementation.

ENet and LZ4 are statically linked; their retained license texts follow.

### ENet

Copyright (c) 2002-2020 Lee Salzman

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

### LZ4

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

## SDL3 local duration fix

The bundled SDL 3.4.10 includes the local Windows DirectInput duration fix in
`cmake/SDL3HapticDuration.cmake`. It preserves the infinite-effect sentinel
instead of multiplying it into a finite duration. This is a local modification,
not an unmodified upstream SDL release. SDL remains under its zlib license.
