# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.1] - 2026-12-27

### Fixed

- Objects returned by `Ucl::Object#[]`, `#at`, `#each`, `#first` and `#last`
  used freed memory once the parsed tree was garbage collected, for example with
  `server = Ucl.parse_file(path)["server"]`, or once they were deleted from
  their parent. The same happened to all strings parsed with `ZeroCopy`.
- `Ucl::Object#[]=` added a second value if the key existed instead of replacing
  it. Assigning an object that already had a key, as in `a["x"] = b["y"]`,
  renamed the key in `b`; such objects are now copied.
- An index on a value that is not an array, for example `obj[0]?` on an object,
  and `Ucl::Object#<<` on an object crashed the program. The lookup now returns
  `nil` and `#<<` raises `Ucl::Error`, as does `#[]=` on a value that is not an
  object, which was ignored. `#[]?` returns `nil` for a negative index instead
  of raising `OverflowError`.
- `Ucl::Object#to_any` only returned the first value of a repeated key such as
  `a = 1; a = 2;`. It now returns an array.
- `Ucl::Object#emit` with `MsgPack` and strings with a null byte were cut off at
  the first null byte.
- `Ucl::Serializable::Unmapped` did not capture the unknown keys, so
  `#ucl_unmapped` was always empty.

## [0.2.0] - 2026-12-23

### Changed

- **Breaking:** `Ucl::Serializable` (and `String.new`, `Int32.new`, `Bool.new`,
  `Float64.new`, ... from a `Ucl::Object`) now raises `Ucl::Error` when a value
  has the wrong UCL type, instead of silently yielding `""`, `0`, `0.0` or
  `false`. For example `term_days = soon` for an `Int32` field, or an unquoted
  `postcode = 12345` for a `String` field, now fail with
  `Error deserializing Account#term_days: Expected Int32, got UCL string "soon"`.
- Integer fields now raise `Ucl::Error` on overflow (e.g. `300` into `Int8`)
  instead of wrapping around.
- Float fields accept UCL integers (`ratio = 2`).

## [0.1.2] - 2026-10-11

### Changed

- Bumped the `ameba` dev dependency from `~> 1.6.0` to `~> 1.7.0` and fixed the
  resulting lint violations (`Style/MultilineStringLiteral`,
  `Style/VerboseNilType`, `Style/HeredocIndent`, `Lint/WhitespaceAroundMacroExpression`,
  `Style/RedundantSelf`, `Lint/SpecEqWithBoolOrNilLiteral`, `Style/RedundantBegin`,
  `Style/PercentLiteralDelimiters`).
- Restructured CI into a `lint` job (format check, ameba, compile check) and a
  `test` job (ubuntu + macos matrix) that depends on it, pinned Crystal to
  `1.20.2`, and added shard caching.
- `Makefile`: `lib/ameba/bin/ameba` now runs `shards build ameba` after
  `shards install`, since ameba 1.7.0 no longer builds its binary via a
  `postinstall` hook.

## [0.1.1]

- Initial tracked release.
