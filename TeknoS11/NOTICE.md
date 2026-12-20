# TeknoS11 Notice

Copyright (c) 2026 Nico Giansanti. All rights reserved.

TeknoS11 and all Tekno-owned portions are proprietary, closed-source
software. TeknoS11 is not offered under an open-source license. No public
permission is granted to use, copy, modify, publish, distribute, sublicense,
or create derivative works from Tekno-owned code or assets.

Possession of a copy does not grant a license to Tekno-owned portions. Their
use or distribution requires separate, explicit written authorization from
Tekno, including the applicable subscriber license terms.

Third-party components remain governed by their respective licenses. Nothing
in this notice limits rights granted under those licenses. The applicable
third-party copyright notices, license terms, and disclaimers are reproduced
in this file; no separate license directory is required for binary releases.

## Third-party components

TeknoS11 uses SDL 3.4.10 (zlib license).
Its complete zlib license is reproduced below. The fetched
SDL source includes the same local Logitech G923 Xbox/PC initialization
workaround as TeknoModel2.

The distributed SDL library also incorporates HIDAPI and yuv2rgb. HIDAPI is
used under its BSD-style license option; yuv2rgb is BSD-3-Clause. Their
copyright notices and complete licenses are reproduced below.

ENet is Copyright (c) 2002-2020 Lee Salzman, under the MIT license.
LZ4 is Copyright (c) 2011-2023 Yann Collet, under the BSD-2-Clause license.
Both complete licenses and disclaimers are reproduced below.
These components implement the direct TPOnline peer transport adapted from
TeknoViper.

The CRT presentation shader adapts Timothy Lottes' public-domain CRT-Lottes
reconstruction through TeknoViper's presentation shader. The original notice
identifies it as public domain: https://github.com/libretro/glsl-shaders/blob/master/crt/shaders/crt-lottes.glsl.

The unmodified YMFM OPN/FM/SSG/ADPCM subset is Copyright (c) 2021,
Aaron Giles, under BSD-3-Clause. Its complete license and disclaimer are
reproduced in the YMFM section below.

The following individually BSD-3-Clause components are incorporated as
standalone adaptations. The complete BSD-3-Clause conditions and disclaimer
are reproduced in the BSD-3-Clause section below:

- Acclaim RAX sound board: Copyright Phil Bennett (BSD-3-Clause).
- ADSP-21xx opcode engine: Copyright Aaron Giles (BSD-3-Clause), reused through
  the first-party TeknoVegas standalone adaptation.
- PlayStation R3000 CPU: Copyright 2003-2017 smf.
- PlayStation Geometry Transformation Engine (GTE): Copyright 2003-2013 smf.
- PlayStation DMA, interrupt, serial, and counter devices: Copyright
  2003-2011 smf.
- PlayStation GPU: Copyright 2003-2014 smf.
- PlayStation Motion Decoder (MDEC): Copyright 2003-2011 smf.
- PlayStation SPU: Copyright pSXAuthor and R. Belmont. The incorporated
  upstream headers state no year, so none is invented here.
- Mitsubishi M37710 CPU: Copyright R. Belmont and Karl Stenerud. The upstream
  headers state no year, so none is invented here.
- Hitachi SH-2 CPU: Copyright Juergen Buchmueller and R. Belmont. The upstream
  source identifies no year, so none is invented here.
- ATAPI CD-ROM command device: Copyright smf. The upstream source identifies
  no year, so none is invented here; standalone additions are credited to
  TeknoM2 contributors.
- Namco C352 PCM: Copyright R. Belmont and superctr. The upstream headers state
  no year; additional code is credited to cync and the hoot development team.
- Yamaha YMF271 OPX synthesis: Copyright superctr. The upstream source states
  no year. The standalone core adapts MAME's BSD-3-Clause implementation.
- CHD CD-sector codec frontend and Reed-Solomon ECC reconstruction:
  Copyright Aaron Giles. The incorporated upstream headers state no year, so
  none is invented here.
- Namco System 11 KEYCUS device behavior: Copyright smf. The incorporated
  upstream headers state no year, so none is invented here.
- Toshiba TLCS-900/H CPU execution core: Copyright Wilbert Pol. The upstream
  headers state no year, so none is invented here.
- Toshiba TMP95C061 on-chip peripheral implementation: Copyright Wilbert Pol
  and Felipe Sanches. The upstream headers state no year, so none is invented
  here.
- Sanyo LC82310 command, buffering, and audio behavior: Copyright windyfairy.
  The upstream headers state no year, so none is invented here.
- Konami System 573 digital I/O board behavior: Copyright smf. The upstream
  headers state no year, so none is invented here.
- Konami System 573 GX700-PWB(F) analog I/O, GX700-PWB(K) kick sensors,
  and GN845 DDR stage wiring:
  Copyright R. Belmont and smf. The upstream header states no year.
- Konami System 573 GE765-PWB(B)A fishing I/O and NEC uPD4701 encoder
  behavior: Copyright R. Belmont, smf, and AJR. No year is stated upstream.
- Konami System 573 digital FPGA decryption, streaming, status, and counter
  behavior: Copyright windyfairy. The upstream headers state no year, so none
  is invented here.
- Micronas MAS3507D I2C, register, memory, gain, mute, compressed-buffer, and
  MPEG frame-count behavior: Copyright Olivier Galibert. The upstream headers
  state no year, so none is invented here.
- Konami System 573 security-cassette wiring plus DS2401, ZS01, X76F041, and
  X76F100 device behavior: Copyright smf. The incorporated upstream headers
  state no year, so none is invented here.
- Konami System 573 memory-card reader, security plate and JVS transport:
  Copyright smf, windyfairy, R. Belmont and Olivier Galibert. No year is
  stated in the incorporated BSD-3-Clause upstream headers.
- Atmel AT28C16 parallel EEPROM behavior: Copyright smf. The incorporated
  upstream headers state no year, so none is invented here.
- ST M48T58 timekeeper behavior: Copyright Aaron Giles and smf. The upstream
  header states no year.
- AMD/Fujitsu, Intel/Sharp, and compatible parallel flash command behavior:
  Copyright Aaron Giles. The incorporated upstream headers state no year, so
  none is invented here.
- NAND flash command behavior: Copyright Raphael Nabet. The incorporated
  upstream headers state no year, so none is invented here.
- National Semiconductor ADC0834 serial converter behavior: Copyright smf.
  The incorporated upstream headers state no year, so none is invented here.
- Namco System 10 MEM(N), MEM(M), and Type 2 data/protection behavior:
  Copyright smf and windyfairy. The incorporated upstream headers state no
  year, so none is invented here.
- Namco System 10 EXIO expansion-board behavior: Copyright windyfairy. The
  incorporated upstream header states no year, so none is invented here.
- H8/3006 and H8/3007 on-chip map and peripheral behavior: Copyright Olivier
  Galibert. The incorporated upstream headers state no year, so none is
  invented here.
- Generic coin-hopper sensor and motor timing behavior: Copyright Aaron Giles.
  The incorporated upstream header states no year, so none is invented here.
- Sony ZN MCU and CAT702 security-device behavior: Copyright smf. The
  incorporated upstream headers state no year, so none is invented here.
- ATA flash-card protocol and Taito unlock behavior: Copyright smf. The
  incorporated upstream headers state no year, so none is invented here.
- Taito G-NET board configuration and startup IRQ workaround: Copyright
  Olivier Galibert and smf. RF5C296 PC Card reset behavior: Copyright smf.
  These upstream headers state no year.
- Panasonic MN10200 CPU: Copyright Olivier Galibert, R. Belmont, and hap. The
  incorporated upstream headers state no year, so none is invented here.
- ZOOM ZSG-2 synthesizer: Copyright Olivier Galibert, R. Belmont, hap, and
  superctr. The incorporated upstream headers state no year, so none is
  invented here.
- Taito ZOOM sound-board behavior: Copyright Olivier Galibert, hap, superctr,
  and cam900. The incorporated upstream headers state no year, so none is
  invented here.
- Namco System 12/23 settings serial sink: Copyright Olivier Galibert. The
  incorporated upstream headers state no year, so none is invented here.
- JVS byte protocol and high-level command behavior: Copyright smf. The
  incorporated upstream headers state no year, so none is invented here.
- JVS host/parser foundation inherited through the audited first-party
  TeknoHornet source: Copyright Olivier Galibert and windyfairy. The inherited
  notice states no year, so none is invented here.
- Konami GQ K054539 PCM and TMS57002 DSP behavior: Copyright Olivier Galibert.
  The incorporated upstream headers state no year, so none is invented here.
- Konami GQ K056800 host/sound interface behavior: Copyright Ville Linde. The
  incorporated upstream headers state no year, so none is invented here.
- Konami GQ/System 573 MB89371 dual UART behavior: Copyright R. Belmont and smf. The
  incorporated upstream headers state no year, so none is invented here.
- Intel 8251 asynchronous UART register behavior: Copyright smf and Robbbert.
  The frozen BSD-3-Clause upstream header states no year.
- Cool Boarders Arcade Jam sound-board wiring: Copyright smf. IDT7202 FIFO
  behavior: Copyright hap. YMZ280B sample-player behavior: Copyright Aaron
  Giles. The frozen BSD-3-Clause upstream headers state no year.
- Capcom QSound DL-1425 high-level DSP implementation: Copyright superctr,
  Valley Bell. The individually BSD-3-Clause upstream headers state no year.
  Its separate firmware is user-supplied media and is not distributed here.
- Konami GQ NCR53CF96/SCSI behavior: Copyright Olivier Galibert. The
  incorporated upstream headers state no year, so none is invented here.
- Konami GV board plus Tokimeki sensor and printer behavior: Copyright
  R. Belmont and smf. The incorporated upstream driver states no year, so
  none is invented here.

These terms apply only to the listed components. They do not license TeknoS11
as a whole or any other Tekno-owned portion.

The incorporated MP3 frame decoder is minimp3
by lieff and contributors. Its upstream header states: “To the extent possible
under law, the author(s) have dedicated all copyright and related and
neighboring rights to this software to the public domain worldwide. This
software is distributed without any warranty.” It identifies the CC0 1.0
public-domain dedication at https://creativecommons.org/publicdomain/zero/1.0/.
The complete CC0 1.0 legal code is reproduced below.

The generated Khronos OpenXR API headers are incorporated to compile the optional
OpenXR/Vulkan host path. They state Copyright 2017-2026 The Khronos Group Inc.
and `Apache-2.0 OR MIT`; TeknoS11 uses the Apache-2.0 option. The complete
Apache License 2.0 is reproduced below. No OpenXR loader, runtime, or Khronos
licensing guide is included in binary releases.

## BSD-3-Clause conditions and disclaimer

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

## Game and manufacturer material

Arcade software, ROM images, disk images, firmware, EEPROM/NVRAM data, manuals,
and other copyrighted game or manufacturer material are not part of TeknoS11
and must not be included in its source tree or internal packages.

## SDL 3.4.10 - zlib license

```text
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
```

## ENet - MIT license

```text
Copyright (c) 2002-2020 Lee Salzman

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

## LZ4 - BSD-2-Clause license

```text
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
```

## YMFM - BSD-3-Clause license

```text
BSD 3-Clause License

Copyright (c) 2021, Aaron Giles
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its
   contributors may be used to endorse or promote products derived from
   this software without specific prior written permission.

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
```

## OpenXR headers - Apache License 2.0

```text
Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS

   APPENDIX: How to apply the Apache License to your work.

      To apply the Apache License to your work, attach the following
      boilerplate notice, with the fields enclosed by brackets "[]"
      replaced with your own identifying information. (Don't include
      the brackets!)  The text should be enclosed in the appropriate
      comment syntax for the file format. We also recommend that a
      file or class name and description of purpose be included on the
      same "printed page" as the copyright notice for easier
      identification within third-party archives.

   Copyright [yyyy] [name of copyright owner]

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```

## minimp3 - CC0 1.0 Universal

```text
Creative Commons Legal Code

CC0 1.0 Universal
    CREATIVE COMMONS CORPORATION IS NOT A LAW FIRM AND DOES NOT PROVIDE
    LEGAL SERVICES. DISTRIBUTION OF THIS DOCUMENT DOES NOT CREATE AN
    ATTORNEY-CLIENT RELATIONSHIP. CREATIVE COMMONS PROVIDES THIS
    INFORMATION ON AN "AS-IS" BASIS. CREATIVE COMMONS MAKES NO WARRANTIES
    REGARDING THE USE OF THIS DOCUMENT OR THE INFORMATION OR WORKS
    PROVIDED HEREUNDER, AND DISCLAIMS LIABILITY FOR DAMAGES RESULTING FROM
    THE USE OF THIS DOCUMENT OR THE INFORMATION OR WORKS PROVIDED
    HEREUNDER.
Statement of Purpose

The laws of most jurisdictions throughout the world automatically confer
exclusive Copyright and Related Rights (defined below) upon the creator
and subsequent owner(s) (each and all, an "owner") of an original work of
authorship and/or a database (each, a "Work").
Certain owners wish to permanently relinquish those rights to a Work for
the purpose of contributing to a commons of creative, cultural and
scientific works ("Commons") that the public can reliably and without fear
of later claims of infringement build upon, modify, incorporate in other
works, reuse and redistribute as freely as possible in any form whatsoever
and for any purposes, including without limitation commercial purposes.
These owners may contribute to the Commons to promote the ideal of a free
culture and the further production of creative, cultural and scientific
works, or to gain reputation or greater distribution for their Work in
part through the use and efforts of others.
For these and/or other purposes and motivations, and without any
expectation of additional consideration or compensation, the person
associating CC0 with a Work (the "Affirmer"), to the extent that he or she
is an owner of Copyright and Related Rights in the Work, voluntarily
elects to apply CC0 to the Work and publicly distribute the Work under its
terms, with knowledge of his or her Copyright and Related Rights in the
Work and the meaning and intended legal effect of CC0 on those rights.
1. Copyright and Related Rights. A Work made available under CC0 may be
protected by copyright and related or neighboring rights ("Copyright and
Related Rights"). Copyright and Related Rights include, but are not
limited to, the following:
  i. the right to reproduce, adapt, distribute, perform, display,
     communicate, and translate a Work;
 ii. moral rights retained by the original author(s) and/or performer(s);
iii. publicity and privacy rights pertaining to a person's image or
     likeness depicted in a Work;
 iv. rights protecting against unfair competition in regards to a Work,
     subject to the limitations in paragraph 4(a), below;
  v. rights protecting the extraction, dissemination, use and reuse of data
     in a Work;
 vi. database rights (such as those arising under Directive 96/9/EC of the
     European Parliament and of the Council of 11 March 1996 on the legal
     protection of databases, and under any national implementation
     thereof, including any amended or successor version of such
     directive); and
vii. other similar, equivalent or corresponding rights throughout the
     world based on applicable law or treaty, and any national
     implementations thereof.
2. Waiver. To the greatest extent permitted by, but not in contravention
of, applicable law, Affirmer hereby overtly, fully, permanently,
irrevocably and unconditionally waives, abandons, and surrenders all of
Affirmer's Copyright and Related Rights and associated claims and causes
of action, whether now known or unknown (including existing as well as
future claims and causes of action), in the Work (i) in all territories
worldwide, (ii) for the maximum duration provided by applicable law or
treaty (including future time extensions), (iii) in any current or future
medium and for any number of copies, and (iv) for any purpose whatsoever,
including without limitation commercial, advertising or promotional
purposes (the "Waiver"). Affirmer makes the Waiver for the benefit of each
member of the public at large and to the detriment of Affirmer's heirs and
successors, fully intending that such Waiver shall not be subject to
revocation, rescission, cancellation, termination, or any other legal or
equitable action to disrupt the quiet enjoyment of the Work by the public
as contemplated by Affirmer's express Statement of Purpose.
3. Public License Fallback. Should any part of the Waiver for any reason
be judged legally invalid or ineffective under applicable law, then the
Waiver shall be preserved to the maximum extent permitted taking into
account Affirmer's express Statement of Purpose. In addition, to the
extent the Waiver is so judged Affirmer hereby grants to each affected
person a royalty-free, non transferable, non sublicensable, non exclusive,
irrevocable and unconditional license to exercise Affirmer's Copyright and
Related Rights in the Work (i) in all territories worldwide, (ii) for the
maximum duration provided by applicable law or treaty (including future
time extensions), (iii) in any current or future medium and for any number
of copies, and (iv) for any purpose whatsoever, including without
limitation commercial, advertising or promotional purposes (the
"License"). The License shall be deemed effective as of the date CC0 was
applied by Affirmer to the Work. Should any part of the License for any
reason be judged legally invalid or ineffective under applicable law, such
partial invalidity or ineffectiveness shall not invalidate the remainder
of the License, and in such case Affirmer hereby affirms that he or she
will not (i) exercise any of his or her remaining Copyright and Related
Rights in the Work or (ii) assert any associated claims and causes of
action with respect to the Work, in either case contrary to Affirmer's
express Statement of Purpose.
4. Limitations and Disclaimers.
 a. No trademark or patent rights held by Affirmer are waived, abandoned,
    surrendered, licensed or otherwise affected by this document.
 b. Affirmer offers the Work as-is and makes no representations or
    warranties of any kind concerning the Work, express, implied,
    statutory or otherwise, including without limitation warranties of
    title, merchantability, fitness for a particular purpose, non
    infringement, or the absence of latent or other defects, accuracy, or
    the present or absence of errors, whether or not discoverable, all to
    the greatest extent permissible under applicable law.
 c. Affirmer disclaims responsibility for clearing rights of other persons
    that may apply to the Work or any use thereof, including without
    limitation any person's Copyright and Related Rights in the Work.
    Further, Affirmer disclaims responsibility for obtaining any necessary
    consents, permissions or other rights required for any use of the
    Work.
 d. Affirmer understands and acknowledges that Creative Commons is not a
    party to this document and has no duty or obligation with respect to
    this CC0 or use of the Work.
```

## SDL bundled HIDAPI - BSD-style license

Additional retained Windows implementation and API header notices:

```text
Alan Ott
Signal 11 Software

libusb/hidapi Team

Copyright 2022, All Rights Reserved.
Copyright 2023, All Rights Reserved.
```

```text
Copyright (c) 2010, Alan Ott, Signal 11 Software
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

    * Redistributions of source code must retain the above copyright notice,
      this list of conditions and the following disclaimer.
    * Redistributions in binary form must reproduce the above copyright
      notice, this list of conditions and the following disclaimer in the
      documentation and/or other materials provided with the distribution.
    * Neither the name of Signal 11 Software nor the names of its
      contributors may be used to endorse or promote products derived from
      this software without specific prior written permission.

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
```

## SDL bundled yuv2rgb - BSD-3-Clause license

```text
Copyright (c) 2016, Adrien Descamps
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

* Redistributions of source code must retain the above copyright notice, this
  list of conditions and the following disclaimer.

* Redistributions in binary form must reproduce the above copyright notice,
  this list of conditions and the following disclaimer in the documentation
  and/or other materials provided with the distribution.

* Neither the name of yuv2rgb nor the names of its
  contributors may be used to endorse or promote products derived from
  this software without specific prior written permission.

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
```
