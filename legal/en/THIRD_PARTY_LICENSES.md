# ZLM Converter — Third-party licences

Terms version 1.0 · Effective 2026-12-19
Copyright © 2026 ZLM Software. All rights reserved.

ZLM Converter uses FFmpeg as a separate program, and contains the Go runtime and standard library and the fonts Alexandria and JetBrains Mono.

## FFmpeg
Source: https://ffmpeg.org · Licence: GNU Lesser General Public License, version 3 or later

This software uses FFmpeg, licensed under the GNU Lesser General Public License (LGPL). ZLM Software does not own FFmpeg. Copyright (c) 2000-2026 the FFmpeg developers. The files are unmodified: FFmpeg n9.1-54-gc04ebf51dc, built by BtbN (https://github.com/BtbN/FFmpeg-Builds/releases/tag/autobuild-2026-12-17-12-44).

FFmpeg is free software: you can redistribute it and/or modify it under the terms of the LGPL. It is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

It runs as a separate program from the folder engine inside the ZLM Converter folder. You may replace its files with your own compatible build; ZLM Converter does not prevent that (Windows protects the files of apps from the Microsoft Store, so use the GitHub edition, the same program, for this), and you may reverse engineer it for debugging such changes. This right comes before any term of use that says otherwise.

Licence texts: the folder engine\licenses inside the ZLM Converter folder holds the GNU LGPL and GPL version 3 and the complete texts and notices of every library below.

Source code: the complete corresponding source of FFmpeg and these libraries, with the build scripts, is offered free of charge, for the GitHub edition and the Microsoft Store edition alike, at https://github.com/z3yim/ZLM-Converter/releases, as the files named ffmpeg-source. The origins are FFmpeg commit c04ebf51dc and BtbN/FFmpeg-Builds commit 0b392d468c422feddf541738819e53fcc5a857c4.

Libraries inside this FFmpeg build:

- GNU libiconv (with gnulib parts): LGPL-2.1-or-later. Copyright (C) 1999-2026 Free Software Foundation, Inc.
- GNU FriBidi: LGPL-2.1-or-later. Copyright (C) 1991-2026 the FriBidi authors
- GNU MP (GMP): LGPL-3.0-or-later. Copyright (C) 1991-2026 Free Software Foundation, Inc.
- libudfread: LGPL-2.1-or-later. Copyright (C) 2014-2026 VLC authors and VideoLAN
- libbluray: LGPL-2.1-or-later. Copyright (C) 2009-2026 the libbluray authors
- libaribb24: LGPL-3.0-or-later. Copyright (C) the aribb24 authors
- Game Music Emu: LGPL-2.1-or-later. Copyright (C) 2003-2026 Shay Green and contributors
- Chromaprint: LGPL-2.1-or-later (own code MIT). Copyright (C) 2010-2016 Lukas Lalinsky
- LAME (libmp3lame): LGPL-2.0-or-later. Copyright (C) 1999-2009 The LAME team and contributors
- libplacebo: LGPL-2.1-or-later. Copyright (C) the libplacebo authors
- GLib: LGPL-2.1-or-later. Copyright (C) the GLib authors
- cairo: LGPL-2.1 or MPL-1.1. Copyright (C) the cairo authors
- Pango: LGPL-2.0-or-later. Copyright (C) the Pango authors
- librsvg: LGPL-2.1-or-later. Copyright (C) the librsvg authors
- libssh: LGPL-2.1-or-later. Copyright (C) 2003-2026 the libssh authors
- OpenAL Soft: LGPL-2.0-or-later. Copyright (C) 1999-2026 the OpenAL Soft authors
- The SoX Resampler library: LGPL-2.1-or-later. Copyright (C) 2007-2018 Rob Sykes
- TwoLAME: LGPL-2.1-or-later. Copyright (C) 2001-2004 Michael Cheng, 2004-2026 the TwoLAME project
- VapourSynth (headers): LGPL-2.1-or-later. Copyright (C) 2012-2026 Fredrik Mellbin
- SRT: MPL-2.0. Copyright (C) 2018-2026 Haivision Systems Inc.
- ZeroMQ (libzmq): MPL-2.0. Copyright (C) the libzmq contributors
- Public Suffix List: MPL-2.0. Copyright (C) the Public Suffix List contributors
- OpenSSL: Apache-2.0. Copyright (C) 1998-2026 The OpenSSL Project Authors
- Mbed TLS: Apache-2.0. Copyright The Mbed TLS Contributors
- OpenCL headers: Apache-2.0. Copyright (c) 2008-2026 The Khronos Group Inc.
- OpenCL ICD loader: Apache-2.0. Copyright (c) 2008-2026 The Khronos Group Inc.
- Vulkan headers: Apache-2.0 or MIT. Copyright 2015-2026 The Khronos Group Inc.
- Vulkan shim loader: MIT. Copyright (c) 2025 Timo Rothenpieler
- Shaderc: Apache-2.0. Copyright The Shaderc Authors
- glslang: BSD-3-Clause and other permissive licences. Copyright (C) 2002-2026 the glslang authors
- SPIRV-Tools: Apache-2.0. Copyright (c) 2015-2026 The Khronos Group Inc.
- SPIRV-Cross: Apache-2.0. Copyright (c) 2014-2026 the SPIRV-Cross authors
- SPIRV headers: MIT. Copyright (c) 2015-2024 The Khronos Group Inc.
- zlib: Zlib. Copyright (C) 1995-2026 Jean-loup Gailly and Mark Adler
- libogg: BSD-3-Clause. Copyright (c) 2002, Xiph.org Foundation
- libvorbis: BSD-3-Clause. Copyright (c) 2002-2020 Xiph.org Foundation
- libtheora: BSD-3-Clause. Copyright (C) 2002-2009 Xiph.org Foundation
- Opus: BSD-3-Clause. Copyright 2001-2023 Xiph.Org, Skype Limited, Octasic and others
- libpng: libpng-2.0. Copyright (c) 1995-2026 The PNG Reference Library Authors
- libxml2: MIT. Copyright (C) 1998-2012 Daniel Veillard, the Libxml2 Contributors
- liblzma (XZ Utils): 0BSD. Copyright (C) The XZ Utils authors and contributors
- Brotli: MIT. Copyright (c) 2009, 2010, 2013-2016 by the Brotli Authors
- FreeType: FTL. Copyright (C) 1996-2026 David Turner, Robert Wilhelm and Werner Lemberg
- Fontconfig: HPND-sell-variant. Copyright (C) 2000-2007 Keith Packard and contributors
- HarfBuzz: MIT-Modern-Variant. Copyright (C) 2010-2022 Google, Inc. and the HarfBuzz authors
- Little CMS: MIT. Copyright (c) 2023 Marti Maria Saguer
- libffi: MIT. Copyright (c) 1996-2026 Anthony Green, Red Hat, Inc and others
- libsamplerate: BSD-2-Clause. Copyright (c) 2012-2016, Erik de Castro Lopo
- libunibreak: Zlib. Copyright (C) Wu Yongwei, Tom Hacohen, Petr Filipsky
- PCRE2: BSD-3-Clause. Copyright (c) 1997-2007 University of Cambridge, 2007-2024 Philip Hazel, 2010-2024 Zoltan Herczeg
- pixman: MIT. Copyright 1987-2026 The Open Group, Digital Equipment Corporation, Keith Packard and others
- VMAF: BSD-2-Clause-Patent. Copyright (c) 2020 Netflix, Inc.
- xxHash library: BSD-2-Clause. Copyright (c) 2012-2021 Yann Collet
- Zstandard: BSD-3-Clause. Copyright (c) Meta Platforms, Inc. and affiliates
- AMD Advanced Media Framework headers: MIT. Copyright (c) 2016 Advanced Micro Devices, Inc.
- NVIDIA codec headers: MIT. Copyright (c) 2010-2026 NVIDIA Corporation
- libaom: BSD-2-Clause. Copyright (c) 2016, Alliance for Open Media
- dav1d: BSD-2-Clause. Copyright (c) 2018-2025, VideoLAN and dav1d authors
- rav1e: BSD-2-Clause. Copyright (c) 2017-2026, the rav1e contributors
- SVT-AV1: BSD-3-Clause-Clear. Copyright (c) 2019-2026, Alliance for Open Media
- libvpx: BSD-3-Clause. Copyright (c) 2010, The WebM Project authors
- libwebp: BSD-3-Clause. Copyright (c) 2010, Google Inc.
- Kvazaar: BSD-3-Clause. Copyright (c) 2021, Tampere University, ITU/ISO/IEC, project contributors
- LCEVCdec: BSD-3-Clause-Clear. Copyright (c) V-Nova International Limited 2014-2026
- libaribcaption: MIT. Copyright (c) 2022 magicxqq
- libass: ISC. Copyright (C) 2006-2016 libass contributors
- libpsl: MIT. Copyright (C) Tim Ruehsen and Libpsl Contributors
- nghttp2: MIT. Copyright (c) 2012, 2014, 2015, 2016 Tatsuhiro Tsujikawa and nghttp2 contributors
- nghttp3: MIT. Copyright (c) 2019 nghttp3 contributors
- sfparse: MIT. Copyright (c) 2023 sfparse contributors
- ngtcp2: MIT. Copyright (c) 2016 ngtcp2 contributors
- curl: curl. Copyright (c) 1996-2026, Daniel Stenberg and many contributors
- libjxl: BSD-3-Clause. Copyright (c) the JPEG XL Project Authors
- Highway: Apache-2.0 or BSD-3-Clause. Copyright The Highway Project Authors
- librist: BSD-2-Clause. Copyright (c) 2019-2020, VideoLAN and librist authors
- LV2: ISC. Copyright 2006-2026 Steve Harris, David Robillard
- Serd: ISC. Copyright 2011-2026 David Robillard
- Zix: ISC. Copyright 2011-2026 David Robillard
- Sord: ISC. Copyright 2011-2026 David Robillard
- Sratom: ISC. Copyright 2012-2026 David Robillard
- Lilv: ISC. Copyright 2011-2026 David Robillard
- Intel Video Processing Library: MIT. Copyright (c) 2020-2026 Intel Corporation
- OpenAPV: BSD-3-Clause. Copyright (c) 2022 Samsung Electronics Co., Ltd.
- OpenCORE AMR: Apache-2.0. Copyright (C) 1998-2009 PacketVideo
- OpenH264: BSD-2-Clause. Copyright (c) 2013, Cisco Systems
- OpenJPEG: BSD-2-Clause. Copyright (c) 2002-2014, Universite catholique de Louvain (UCL), Belgium, and the OpenJPEG authors
- libopenmpt: BSD-3-Clause. Copyright (c) 2004-2026, OpenMPT Project Developers and Contributors
- SDL: Zlib. Copyright (C) 1997-2026 Sam Lantinga
- Snappy: BSD-3-Clause. Copyright 2011, Google Inc.
- uavs3d: BSD-3-Clause. Copyright (c) 2018-2026 the uavs3d contributors
- libva: MIT. Copyright (c) 2007-2026 Intel Corporation and the libva authors
- VVenC: BSD-3-Clause-Clear. Copyright (c) 2019-2026, Fraunhofer-Gesellschaft
- zimg (with graphengine): WTFPL. Copyright the zimg authors
- fast_float: MIT. Copyright (c) 2021 The fast_float authors
- mingw-w64 runtime and winpthreads: ZPL-2.1, MIT and BSD-3-Clause parts. Copyright (c) 2009-2026 the mingw-w64 project
- mingw-std-threads: BSD-2-Clause. Copyright (c) 2016, Mega Limited
- GCC runtime libraries (libgcc, libstdc++, libgomp): GPL-3.0-or-later WITH GCC-exception-3.1. Copyright (C) 1987-2026 Free Software Foundation, Inc.
- Rust standard library and the Rust packages of librsvg and rav1e: MIT, Apache-2.0, BSD, MPL-2.0 (see the list). Copyright the Rust project contributors and each package's authors

## Go runtime and standard library (go1.27.5)
Source: https://go.dev · Licence: BSD-3-Clause

Copyright 2009 The Go Authors.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

- Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
- Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.
- Neither the name of Google LLC nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## Fonts: Alexandria and JetBrains Mono
ZLM Converter draws its interface with two fonts that are embedded, unmodified, in ZLMConverter.exe and its setup, and loaded only for ZLM Converter itself (they are not installed in Windows):

- Alexandria (variable font, Arabic and Latin), version 5.100. Copyright 2022 The Alexandria Project Authors (https://github.com/Gue3bara/Alexandria). Source: https://github.com/google/fonts/tree/main/ofl/alexandria
- JetBrains Mono (variable font), version 2.211. Copyright 2020 The JetBrains Mono Project Authors (https://github.com/JetBrains/JetBrainsMono). Source: https://github.com/google/fonts/tree/main/ofl/jetbrainsmono

Both fonts are licensed under the SIL Open Font License, Version 1.1. This license is copied below, and is also available with a FAQ at: https://openfontlicense.org

### SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007

PREAMBLE The goals of the Open Font License (OFL) are to stimulate worldwide development of collaborative font projects, to support the font creation efforts of academic and linguistic communities, and to provide a free and open framework in which fonts may be shared and improved in partnership with others.

The OFL allows the licensed fonts to be used, studied, modified and redistributed freely as long as they are not sold by themselves. The fonts, including any derivative works, can be bundled, embedded, redistributed and/or sold with any software provided that any reserved names are not used by derivative works. The fonts and derivatives, however, cannot be released under any other type of license. The requirement for fonts to remain under this license does not apply to any document created using the fonts or their derivatives.

DEFINITIONS "Font Software" refers to the set of files released by the Copyright Holder(s) under this license and clearly marked as such. This may include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the copyright statement(s).

"Original Version" refers to the collection of Font Software components as distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting, or substituting -- in part or in whole -- any of the components of the Original Version, by changing formats or by porting the Font Software to a new environment.

"Author" refers to any designer, engineer, programmer, technical writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS Permission is hereby granted, free of charge, to any person obtaining a copy of the Font Software, to use, study, copy, merge, embed, modify, redistribute, and sell modified and unmodified copies of the Font Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components, in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled, redistributed and/or sold with any software, provided that each copy contains the above copyright notice and this license. These can be included either as stand-alone text files, human-readable headers or in the appropriate machine-readable metadata fields within text or binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font Name(s) unless explicit written permission is granted by the corresponding Copyright Holder. This restriction only applies to the primary font name as presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font Software shall not be used to promote, endorse or advertise any Modified Version, except to acknowledge the contribution(s) of the Copyright Holder(s) and the Author(s) or with their explicit written permission.

5) The Font Software, modified or unmodified, in part or in whole, must be distributed entirely under this license, and must not be distributed under any other license. The requirement for fonts to remain under this license does not apply to any document created using the Font Software.

TERMINATION This license becomes null and void if any of the above conditions are not met.

DISCLAIMER THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM OTHER DEALINGS IN THE FONT SOFTWARE.

## Windows
ZLM Converter uses fonts and programming interfaces that are part of Microsoft Windows (Segoe Fluent Icons or Segoe MDL2 Assets for icons, and Segoe UI only if the embedded fonts cannot be loaded). They are not distributed with ZLM Converter.
