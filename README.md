## FML (Fast Math Library)

FML is a general-purpose header-only C++26 mathematics library for graphics, game development and numerical computations.

The implementation uses dimension-based algorithms and compiler autovectorization, with specialized operations for small vectors and matrices.

### Features

* Vectors and matrices with arbitrary dimensions of two or greater
* Specialized 2D, 3D and 4D arithmetic
* Floating-point and fixed-width integer types
* Quaternion arithmetic and interpolation
* Affine and rigid transformations
* View and projection matrices
* Geometric primitives and intersection tests
* Scalar and component-wise mathematical functions
* Color operations and color space conversions
* 256 named colors
* Bit operations and packed data formats
* Batch processing and structure of arrays views
* Padded GPU vector and matrix representations
* Compile-time constants and `constexpr` operations
* No dynamic allocations for fixed-size arithmetic
* No handwritten SIMD intrinsics or assembly
* No fast-math requirement
* No external runtime or library dependencies

### Basic Usage

Add the `include` directory to the compiler's include paths.

```cpp
#include <fml/fml.h>

using namespace fml;

constexpr vec3f a{1, 2, 3};
constexpr vec3f b{4, 5, 6};

constexpr auto product = dot(a, b);
constexpr auto normal = cross(a, b);
const auto direction = normalize(a);
```

### Compiler portability and migration

The installed header is `<fml/fml.h>`. All library symbols are under `fml` (including `fml::colors`). Update the include path, namespace qualifications and any compiler configuration macros when moving from an earlier release.

The fixed-size matrix import/export paths use `std::index_sequence`, `std::array` and ordered fold expressions. Checked inversion of 2x2 and 3x3 float matrices and 2x2 through 4x4 double matrices uses compile-time elimination stages and retains scaled pivoting, wide intermediates and two-sided residual checks. A flat, constexpr matrix constructor is used for double-precision translation matrices. Other scalar types keep the direct column constructor. Larger matrices use general algorithms. No source-level ISA dispatch, SIMD intrinsics, inline assembly or fast-math options are introduced by these optimizations.

Define `FML_DISABLE_INLINE_HINTS` to disable force-inline attributes. Define `FML_DISABLE_FLATTEN` to disable the existing GCC flatten attribute. Both switches must be consistent across translation units. The small-vector coordinate aliases still use the compiler's anonymous-struct extension.

### Additional performance refinement

The current release uses direct ordered min/max reductions for selected small vectors and a short-circuit compile-time fold for four-component finiteness checks. Direct column construction removes matrix casts from `matrix_cross4` and double-precision single-axis Euler matrices.

The rotation conversion reads the 3x3 block of a 4x4 matrix directly. The 4x4 orthonormality check evaluates the ten distinct entries of the symmetric Gram matrix. Small vector classification, reductions and fixed-size outer products expose independent lanes to the compiler. RGB9E5 and binary16 packing assume IEEE binary32 float with the conventional bit layout. The adjacent-value shortcut checks the representation and uses std::nextafter at range boundaries.

### Types

Vectors and matrices support generic dimensions and predefined type aliases.

```cpp
vec3f position{1, 2, 3};
vec3d precise_position{1, 2, 3};
vec3i grid_position{1, 2, 3};
mat4f transform{1.0f};
quatf rotation{};

vector<float, 8> values{};
matrix<double, 6, 4> rectangular{};
```

Type suffixes are `f`, `d`, `ld` for floating-point types and `b`, `ub`, `s`, `us`, `i`, `ui`, `l`, `ul` for signed and unsigned 8, 16, 32 and 64-bit integers. Quaternion types use floating-point scalars.

Matrices use column-major storage and are indexed as `m[column][row]`. A default matrix is zero initialized, while a single scalar initializes its diagonal. A default quaternion represents the identity rotation.

Vectors with two to four components expose spatial, color and texture coordinate aliases through compiler extensions. Use the primary `x`, `y`, `z`, `w` fields in constant expressions.

### Conversions

Scalar types and dimensions can be converted using `cast()`.

```cpp
vec3f position{1, 2, 3};
const auto precise = position.cast<double>();
const auto extended = position.cast<float, 4>();

mat4f transform{1.0f};
const auto upper = transform.cast<float, 3, 3>();
```

Vector expansion fills new components with zero. Matrix conversion preserves the overlapping upper-left block and initializes newly introduced diagonal entries to one.

### Matrices and Transformations

```cpp
const auto model = translation_matrix(vec3f{0, 0, -5})
                 * scale_matrix(vec3f{2, 2, 2});

const auto point = model * vec4f{1, 0, 0, 1};
const auto inverse_model = inverse(model);
```

Matrix multiplication uses column vectors. Component-wise matrix multiplication is available through `matrix_comp_mult()`.

### Quaternions

```cpp
const auto rotation = angle_axis(HALF_PI<float>, vec3f{0, 1, 0});
const auto direction = rotate_unit(rotation, vec3f{1, 0, 0});
const auto matrix = mat4_cast(rotation);
```

Quaternions store components in `w, x, y, z` order. Rotation axes and quaternions must be normalized for operations requiring unit inputs.

### Camera and Projections

```cpp
const auto view = look_at_rh(
    vec3f{0, 2, 5}, vec3f{0, 0, 0}, vec3f{0, 1, 0});

const auto projection = perspective_rh_zo(
    60.0f * DEG_TO_RAD<float>, 16.0f / 9.0f, 0.1f, 1000.0f);

const auto view_projection = projection * view;
```

Perspective, orthographic and frustum projections support right-handed and left-handed coordinates, with zero-to-one and negative-one-to-one depth conventions. Reverse Z and infinite perspective projections are also available. Angles are expressed in radians. Projection matrices do not apply a Y flip.

### Geometry

```cpp
aabb<float> bounds{{-1, -1, -1}, {1, 1, 1}};
ray<float> line{{0, 0, 5}, {0, 0, -1}};

const bool inside = bounds.contains(vec3f{0, 0, 0});
const auto hit = intersect(line, bounds);
```

### Rectangles and clipping

`rect<T>` stores `x, y, w, h` (origin and extents). `rect<>` defaults to float.
`rect_t<T>` is an alias. Use `rectf`, `rectd`, `rectld`, or any integer suffix listed under Types.
All coordinates must use the same scalar type. Explicit conversion with `cast<U>()`
follows the same representability requirements as vector casts.

```cpp
constexpr fml::recti viewport{0, 0, 800, 600};
constexpr fml::recti panel{{760, 550}, {100, 80}};
constexpr auto clip = fml::intersect(viewport, panel);
static_assert(clip == fml::recti{760, 550, 40, 50});
static_assert(!viewport.contains({800, 0}));
static_assert(fml::intersects(viewport, panel));

fml::recti output{};
if (fml::intersect(viewport, panel, output)) {
    // output holds the clipped region. A miss leaves output unchanged.
}
```

* The half-open intervals `[x, x+w)` and `[y, y+h)` exclude the right and bottom edges.
  Touching edges alone give no hit. A nonpositive extent makes the rectangle empty.
  Empty rectangles never contain or intersect anything, including other empty rectangles.
* Integer comparisons and clipping avoid signed overflow and unsigned endpoint wrap.
  Even a rectangle that extends beyond the largest coordinate can be queried.
  Floating-point endpoints are computed in T. Nonfinite, overflowing or collapsed
  intervals are empty under normal IEEE floating-point semantics. The returned extents
  follow floating-point rounding.
* `a.intersect(b)` and `intersect(a,b)` return an optional rectangle. Use
  `a.overlaps(b)`, `a.intersects(b)` or `intersects(a,b)` for a boolean.
  `contains` accepts a point or another rectangle. `position()`, `size()`,
  `width()`, `height()` and `empty()` are constexpr.
* `intersects_batch(query, boxes, out)` takes a span of rectangles or a
  `soa_view<const T,4>` with x/y/w/h planes, plus a separate byte per result.
  It writes 0 or 1. Mismatched sizes return false without writes.
  Input and output must not overlap. The loop computes 32 independent flags at
  a time, then handles the tail without reading past the end.

```cpp
std::array<fml::rectf, 2> boxes{{{1,1,2,2}, {10,0,1,1}}};
std::array<std::uint8_t, 2> hits{};
bool ok = fml::intersects_batch(fml::rectf{0,0,10,10}, boxes, hits);
// ok == true, hits == {1, 0}
```

For 3D geometry, `intersect(aabb, aabb)` returns the optional common box.
`intersects` handles two boxes or a sphere and a box in either argument order.
Use ordered finite AABB endpoints. As in the original 3D API, touching faces count.
The ray/box test evaluates independent intervals for nonparallel rays. If floating-point
traps are enabled, a later axis may now raise an exception even after an earlier miss.

### Colors and Packing

```cpp
constexpr color gold = colors::GOLD;
const auto linear = srgb_to_linear(gold);

const auto packed = pack_unorm4x8(gold);
const auto unpacked = unpack_unorm4x8(packed);
```

Named colors use sRGB values. Convert them to linear RGB when needed for lighting calculations. The library also provides normalized integer, integer and half-precision floating-point packing formats.

### Checked Operations

```cpp
const auto direction = try_normalize(vec3f{0, 0, 0});
const auto result = try_inverse(mat4f{});
```

Checked operations return `std::optional` to indicate failure. Unchecked operations require valid mathematical inputs and representable values. Integer arithmetic follows C++ rules.

### Compiler Optimization

On GCC, `transform_points()` uses `[[gnu::flatten]]` to encourage inlining during batch transformations. To disable this optimization, define `FML_DISABLE_FLATTEN` consistently in all translation units using the library.

Vector and matrix operations use dimension-based specialization for sizes 2, 3 and 4, with general algorithms for larger dimensions. The library does not select algorithms based on CPU instruction set extensions. Scalar compiler math builtins may be used where supported, with portable fallbacks. No handwritten SIMD intrinsics, inline assembly or fast-math flags are required.

### Intended Use

* Real-time rendering
* Camera and object transformations
* Skeletal animation
* Geometry and collision calculations
* Visibility and frustum testing
* Color processing
* GPU data preparation
* Numerical and parallel data processing

### License Notices

<details>
<summary>Third-party attribution and license notices</summary>

#### Third-party color attribution

```text
Named RGB values: X.Org rgb.txt as installed by Debian x11-common, plus selected CSS and conventional named colors. Original X11 values take precedence. Source data identifiers and RGB triplets only.

Source Package: xorg
Debian/Ubuntu package authors: Branden Robinson, Fabio M. Di Nitto, Daniel
                               Stone and others

Copyright 2004-2005 Canonical Ltd.

Permission is hereby granted, free of charge, to any person obtaining a
copy of this software and associated documentation files (the "Software"),
to deal in the Software without restriction, including without limitation
the rights to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.  IN NO EVENT SHALL
SOFTWARE IN THE PUBLIC INTEREST, INC. BE LIABLE FOR ANY CLAIM, DAMAGES OR
OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.

Except as contained in this notice, the name of Canoncial Ltd. shall not be
used in advertising or otherwise to promote the sale, use or other dealings
in this Software without prior written authorization from Canonical Ltd.

-------------------------------------------------------------------------------
Copyright 1996-2002 Software in the Public Interest, Inc.

Permission is hereby granted, free of charge, to any person obtaining a
copy of this software and associated documentation files (the "Software"),
to deal in the Software without restriction, including without limitation
the rights to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.  IN NO EVENT SHALL
SOFTWARE IN THE PUBLIC INTEREST, INC. BE LIABLE FOR ANY CLAIM, DAMAGES OR
OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.

Except as contained in this notice, the name of Software in the Public
Interest, Inc. shall not be used in advertising or otherwise to promote the
sale, use or other dealings in this Software without prior written
authorization from Software in the Public Interest, Inc.

--------------------------------------------------------------------------------
Copyright 1998-2007 Branden Robinson <branden@debian.org>.
Copyright 2000, 2003, 2004 Progeny Linux Systems, Inc.
Copyright 1996 Stephen Early
Copyright 1997 Mark Eichin
Copyright 2005 David Nusinow

This is free software; you may redistribute it and/or modify
it under the terms of the GNU General Public License as
published by the Free Software Foundation; either version 2,
or (at your option) any later version.

This is distributed in the hope that it will be useful, but
WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License with
the Debian operating system, in /usr/share/common-licenses/GPL;  if
not, write to the Free Software Foundation, Inc., 51 Franklin St,
Fifth Floor, Boston, MA 02110-1301, USA.

--------------------------------------------------------------------------------
© 2010-2011 Cyril Brulebois <kibi@debian.org>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

#### GLM reference license

```text
================================================================================
OpenGL Mathematics (GLM)
--------------------------------------------------------------------------------
GLM is licensed under The Happy Bunny License or MIT License

================================================================================
The Happy Bunny License (Modified MIT License)
--------------------------------------------------------------------------------
Copyright (c) 2005 - G-Truc Creation

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

Restrictions:
 By making use of the Software for military purposes, you choose to make a
 Bunny unhappy.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

================================================================================
The MIT License
--------------------------------------------------------------------------------
Copyright (c) 2005 - G-Truc Creation

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

</details>
