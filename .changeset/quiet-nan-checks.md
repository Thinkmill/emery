---
'emery': patch
---

Fixed `isInfinite` and `isFloat` returning `true` for `NaN`. `isFloat` also no longer returns `true` for `Infinity` and `-Infinity`.
