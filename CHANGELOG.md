# Changelog

## Unreleased
- **Added:** picture-shape selection in `black.ini` (`aspect = 4:3 | 16:9 | 16:10`); 16:10 fills a 16:10 panel.
- **Fixed:** joiner-perception symbols now link under MSVC (`extern "C"` on their definitions).
- **Fixed:** `black.exe` stub links under MSVC and clang/mingw (per-compiler link options).
- **Fixed:** `aspect` value parse compared pointers; now `strcmp`.
- **Note:** Linux cross-build is still partial (clang MS-asm quirks); CI MSVC is the reliable build path.