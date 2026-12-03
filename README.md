librsvg
=======

librsvg is a C library that renders Scalable Vector Graphics (SVG) to Cairo surfaces.  The shared library, headers, and pkg-config module are **librsvg-2.0**.  The soname is **librsvg-2.so.2**. Originally written by Raph Levien.  This is an independent continuation of the C implementation.  It is not part of the GNOME project and is not affiliated with it.



Version **2.63.5**. C library with nested SVG `<image>` at device resolution, EXIF / `image-orientation` (`from-image` | `none`), `--unlimited` (decoded pixels 512 MiB and `data:` URIs 256 MiB; other limits stay), and invalid `feConvolveMatrix` order as a no-op.

Project page:

    https://familybusinesssoftware.com/oss/librsvg
    
    https://github.com/oss-fbs/librsvg

The public C API matches librsvg-2.0.  Viewport, stylesheet,
cancellable-render, and the other 2.46–2.59 entry points are present.
Programs written against librsvg 2.40 through 2.63 keep the same
headers and link line.

It renders non-animated SVG and SVGZ: CSS styling, filters, masks,
clip paths, and SVG `<image>` rasters (PNG, JPEG, GIF, WebP, BMP;
optional AVIF).  A gdk-pixbuf loader (`libpixbufloader-svg`) and
`rsvg-convert` are included.

rsvg-convert uses GLib GOption.  It accepts `--stylesheet` / `-s`,
stdin (`-` or no filename), `-f pdf` and `pdf1.4` … `pdf1.7`,
`--page-width` / `--page-height` / `--left` / `--top`, `-w` / `-h`
as CSS lengths (`100`, `100px`, `2in`, `50mm`), and
`-l` / `--accept-language` for `systemLanguage`.  Bash completion
installs as
`/usr/share/bash-completion/completions/rsvg-convert`.

Dependencies
------------

Required: GLib, GIO, libxml2, cairo, pango (pangocairo / pangoft2),
gdk-pixbuf.  Stylesheets use the in-tree **css/** engine.  A system
CSS library is not used.

Raster decoders (each **auto** at configure time):

| Format | Library                 | Disable          |
| ------ | ----------------------- | ---------------- |
| PNG    | libpng                  | `--disable-png`  |
| JPEG   | libjpeg / libjpeg-turbo | `--disable-jpeg` |
| GIF    | giflib                  | `--disable-gif`  |
| WebP   | libwebp                 | `--disable-webp` |
| BMP    | in-tree decoder         | `--disable-bmp`  |
| AVIF   | libavif                 | `--disable-avif` |

`--enable-*` without the corresponding library is an error for
PNG/JPEG/GIF/WebP/AVIF.  `--enable-bmp` needs no extra library.
`--disable-*` omits that decoder.

Limits
------

`--unlimited` / `RSVG_HANDLE_FLAG_UNLIMITED` raises only the decoded-pixel
and `data:` URI caps.  Side length, file nesting, layer nesting, and
Cairo coordinates stay at their default values.

File nesting (XInclude, cross-document references, CSS `@import`) is
limited to 20.  Exceeding it is a load error: “maximum nesting depth
exceeded”.  CSS `@import` also keeps a tighter sub-limit of 8.

Layer nesting during drawing is limited to 500 discrete layers on
glibc and 50 on musl.  Exceeding it is a render error: “maximum layer
nesting depth exceeded”.

Path and text coordinates outside Cairo’s 24.8 fixed-point range (a
bit over ±8 million) are skipped.

SVG `<image>` rasters:

| Cap               | Default                 | With `--unlimited` |
| ----------------- | ----------------------- | ------------------ |
| Side length       | 32767 px                | same               |
| Decoded pixels    | 128 MiB                 | 512 MiB            |
| `data:` URI size  | 64 MiB                  | 256 MiB            |
| File nesting      | 20                      | same               |
| Layer nesting     | 500 (glibc) / 50 (musl) | same               |
| Cairo coordinates | ±8,388,608              | same               |

Dimensions and `data:` size are checked before allocating the decode
buffer.  Stylesheet buffers may still be rejected.

**Why these limits exist**

Unlimited renderer is dangerous in a multi-user or desktop environment. librsvg is intended for desktop use — icons, theme assets, UI graphics, and similar reasonably sized SVG content — not for arbitrarily large or untrusted graphics. The resource limits exist to protect the system from accidental or malicious SVGs that would otherwise consume unbounded memory or CPU.  

Defaults
--------

`RsvgHandle` and `rsvg-convert` default to 96 DPI.
96 DPI has been the default since librsvg 2.52.  The previous
default (pre-2.52) was 90 DPI.  For compatibility with older
scripts or expected output, use:

    rsvg-convert -d 90 -p 90

Building
--------

See `INSTALL`.  Typical sequence:

    ./configure --prefix=/usr
    make
    make DESTDIR="$PWD/stage" install

Do not run plain `make install` onto a live system prefix.

**Fil-C.** Optional memory-safe compiler:

    ./configure --enable-filc

`--enable-filc` takes `auto`, `yes`, or `no`.  The default is `no`
(ordinary compiler).  Configure with no Fil-C flag is unchanged.
`auto` uses `filcc` when found and otherwise falls back.  `yes`
requires `filcc` and fails if it is missing.

This builds librsvg with the Fil-C memory-safe C compiler.  Fil-C
adds runtime checks that catch buffer overflows, use-after-free, and
other memory errors that ordinary C would not stop, making the
library harder to exploit.  Fil-C has its own ABI, so a Fil-C
librsvg can only link against Fil-C-built dependencies.

C++
---

Optional header-only wrapper in `cpp/` (`librsvg.hpp`).  It is not
built, linked, or installed by `make`.  Link the C library as usual.

**API.** `rsvg::Handle` is a move-only owner of an `RsvgHandle`.  The
destructor calls `g_object_unref`.  Failures throw `rsvg::Error`
(`std::runtime_error`).

Load: `from_file`, `from_data`, `from_gfile`, `from_stream`,
`read_stream`.
Setup: `set_dpi`, `set_base_uri`, `set_base_gfile`, `set_stylesheet`,
`set_cancellable_for_rendering`.
Render: `render_document`, `render_layer`, `render_element`.
Geometry: `geometry_for_layer`, `geometry_for_element`,
`intrinsic_size_in_pixels`, `intrinsic_dimensions`, `has_sub`.

**Example.** From `cpp/`:

    c++ -std=c++11 -I. example.cpp \
        $(pkg-config --cflags --libs librsvg-2.0 cairo cairo-png)

Run from `cpp/` so `../examples/icon.svg` is found.  The sample loads
that file, sets 96 DPI, queries pixel size, calls `render_document`,
and writes `example-out.png`.

Licence
-------

The library (`librsvg-2.so`) is GNU Library GPL v2 or later
(`LICENCE-LIB`): you may link it from other programs; the library
itself stays under that license.  The tools (`rsvg-convert` and
similar) are GNU GPL v2 only (`LICENCE`; COPYING does not add
“or later”).  `rsvg-convert --version` prints GPL-2.0-only.
See `COPYING` for this map.

Release
-------

Download and signature:

    https://familybusinesssoftware.com/oss/librsvg/download
    
    https://github.com/oss-fbs/librsvg

writes `librsvg-c-2.63.5.tar.xz` only under `../pkg/`.
The tarball is source only (C tree, tests, autotools).  Sample
packaging lives in git `dist/`,
not in the public source archive.
`.git/`, `.gitignore`, and maintainer key files are omitted from
the tarball.  The public key for signatures is on the project page
and in the git tree (`oss-familybusinesssoftware.com-pubkey.asc`).
`make dist-release` is an alias of `pkg`.  `make crux` writes under
`../pkg/`.  `make deb` writes Debian packages under `../debpkg/`.
Neither installs onto a live prefix or runs pkgmk.

    cd ../pkg
    gpg --detach-sign --armor librsvg-c-2.63.5.tar.xz
    sha256sum librsvg-c-2.63.5.tar.xz > SHA256SUMS
    gpg --detach-sign --armor SHA256SUMS

Further reading
---------------

- `INSTALL` — configure flags, DESTDIR/stage, `make check-asan`, generic Autotools notes
- `deb/INSTALL.md` — Debian/Devuan local-deb install (apt one-shot)
- `tests/README` — optional `make fuzz-css` / `fuzz-afl` / `fuzz-bmp` (not `make check`)
- `NEWS` — user-visible changes
- `COPYING` — which files use which license
- `LICENCE-LIB` — library license (GNU Library GPL v2 or later)
- `LICENCE` — tools license (GNU GPL v2)
- `doc/html/` — API reference (Doxygen; `doxygen doc/Doxyfile` or `make html`)
- `doc/html/examples.html` — curated C samples (`examples/` in the tree)
- `cpp/README` — optional C++ wrapper (header-only; not in `make`)
- `rsvg-convert(1)` — command-line converter
