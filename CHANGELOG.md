# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/) (while the version is 0.x, minor
versions may change the API).

## [0.1.9] - 2026-12-29

### Fixed

- Dashed inside/outside strokes with butt caps stay on their side of the
  shape at corners sharper than 90°: a dash ending at (or just before) such a
  corner used to poke past the other edge, as only round and square caps were
  clipped to the shape. Aligned dashes are now clipped whatever their cap.

## [0.1.8] - 2026-11-20

### Added

- `init(wasm)` can load the WebAssembly binary from a URL, a `Response`, the
  bytes or a compiled `WebAssembly.Module`, instead of the copy embedded in
  the package: a smaller download, compiled while it downloads. The package
  exports the file as `stroke-outline/stroke_outline.wasm` (with Vite:
  `import wasmUrl from 'stroke-outline/stroke_outline.wasm?url'`). `init()`
  with no argument works as before.

### Changed

- The embedded copy of the binary is now in a module of its own, which `init`
  only imports when it gets no argument, so bundlers put it in a separate file
  that apps passing the `.wasm` never load. The WASM module itself is built
  with a separate `.wasm` (no longer `SINGLE_FILE`); the raw module fetches it
  from next to itself, or takes the bytes as `createModule({ wasmBinary })`.

## [0.1.7] - 2026-11-20

### Fixed

- A segment shorter than half the stroke width at a corner no longer adds a
  wedge outside the stroke. Where the inner side of such a corner can't be
  trimmed (the offset edges don't cross within the segments), the outline now
  passes through the corner, as Skia's stroker does, instead of beveling
  straight across. The wedge showed at open ends with butt or square caps,
  such as a piece of a path cut just past a corner.

## [0.1.6] - 2026-11-17

### Fixed

- Where strokes of different subpaths overlap, nonzero now fills the overlap.
  A closed subpath's outline wound the subpath's own way, while an open
  subpath's (and a dash's) always wound the other way, so a closed subpath
  drawn counterclockwise (in y-up coordinates) and an open stroke crossing it,
  or two closed subpaths drawn in opposite directions, cancelled out and left
  a hole, as in an envelope icon's frame and flap. `clip_to_shape`'s output
  had the same problem.

### Changed

- Every outline contour now winds the same way: the stroke on its right
  (negative signed area in y-up coordinates). Open strokes and dashes are
  unchanged; outlines of closed subpaths drawn counterclockwise, and
  `clip_to_shape`'s output, are now walked the other way, with the same
  geometry.

## [0.1.5] - 2026-11-16

### Changed

- `stroke-outline/package.json` is exported, for tools that read it.

## [0.1.4] - 2026-11-13

### Fixed

- Curved outlines are now within about 0.1% of the stroke width of the exact
  outline. Curves were offset without checking the result, so on sharply bent
  curves the outline could be off by up to ~15% of the width.
- Curved outlines no longer depend on the coordinate scale. A fixed threshold
  dropped or added pieces at very small and very large sizes: at 1e-4 units,
  outlines could be off by more than the stroke width.

### Changed

- Sharply bent curves get more outline segments, about twice as many, and
  stroking them takes up to about twice as long.

## [0.1.3] - 2026-11-11

### Fixed

- `Path.arcTo` (and C++ `Path::arc_to`) no longer adds a zero-length line when
  the arc ends where it starts; like an SVG `A` command with identical end
  points, it now adds nothing (SVG spec F.6.2).

## [0.1.2] - 2026-11-09

### Fixed

- Browser bundlers (e.g. Vite) no longer warn that `node:module` "has been
  externalized for browser compatibility" when building an app that uses the
  package. Node 20+ is still supported.

### Changed

- The npm package's homepage link now points to the docs site,
  https://yyyk.github.io/stroke-outline/.

## [0.1.1] - 2026-11-09

### Fixed

- The npm package of 0.1.0 contained a debug build of the WebAssembly module
  by mistake: about 9.4 MB unpacked instead of 0.3 MB, and unoptimized, so
  slower. 0.1.1 is the optimized build; the API and results are unchanged. The
  C++ library is unaffected.

## [0.1.0] - 2026-11-09

First release: a C++20 library, and an npm package built from it for
WebAssembly.

### Stroking

- Turns a path into the outline of its stroke, to be filled with the nonzero
  rule. Lines, quadratic and cubic Béziers and SVG arcs in; curves stay curves
  in the outline.
- Joins: miter (with a miter limit), bevel and round. Caps: butt, square and
  round. Zero-length subpaths draw dots with round or square caps.
- Dashes with an offset, restarting at every subpath, with dots for zero-length
  dashes. Patterns that would produce more than about 100,000 dashes stroke
  solid.
- Inside and outside strokes of closed subpaths, relative to the fill of the
  whole path (holes included) under the nonzero or even-odd rule.
- `clip_to_shape` / `clipToShape`: resolves strokes wider than the shape, or
  overlapping each other, into simple contours that fill the same under
  nonzero and even-odd.
- Results are the same at any scale.

### SVG

- Full SVG path syntax in. Malformed data is used up to the first error, as SVG
  renders it, and the error says what went wrong and where
  (`"expected a number at position 11"`).
- SVG path data out, with at least the requested number of decimals and more
  for small paths.

### C++ API

- `build_outline(path, settings)` and `build_outline(d, settings[, error])`
  return the outline as a `Path`.
- `Path`: a builder (`move_to`, `line_to`, `quad_to`, `cubic_to`, `arc_to`,
  `close`), `Path::from_svg`, `to_svg` and `for_each`.
- CMake install rules and a package: `find_package(stroke_outline)`, target
  `stroke_outline::stroke_outline`.

### JavaScript API (npm package `stroke-outline`)

- `init()`, then `buildOutline(path | d, options?)` returns the outline as a
  `Path` with `commands`, `toSVG()` and `error`.
- `Path` builder and `pathFromSVG(d)`. Options are partial, with defaults;
  unknown values throw a `TypeError`.
- TypeScript types included. The WebAssembly binary is embedded, so it works
  in browsers, workers and Node 20+ with no bundler setup.

[0.1.9]: https://github.com/yyyk/stroke-outline/releases/tag/v0.1.9
[0.1.8]: https://github.com/yyyk/stroke-outline/releases/tag/v0.1.8
[0.1.7]: https://github.com/yyyk/stroke-outline/releases/tag/v0.1.7
[0.1.6]: https://github.com/yyyk/stroke-outline/releases/tag/v0.1.6
[0.1.5]: https://github.com/yyyk/stroke-outline/releases/tag/v0.1.5
[0.1.4]: https://github.com/yyyk/stroke-outline/releases/tag/v0.1.4
[0.1.3]: https://github.com/yyyk/stroke-outline/releases/tag/v0.1.3
[0.1.2]: https://github.com/yyyk/stroke-outline/releases/tag/v0.1.2
[0.1.1]: https://github.com/yyyk/stroke-outline/releases/tag/v0.1.1
[0.1.0]: https://github.com/yyyk/stroke-outline/releases/tag/v0.1.0
