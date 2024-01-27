# Lib.h

Defines user default types, as well some useful macros.


## Types

- `i8`, `i16`, `i32`, `i64` - signed integers with 8, 16, 32, 64 bits, respectively.
- `u8`, `u16`, `u32`, `u64` - unsigned integers with 8, 16, 32, 64 bits, respectively.
- `f32`, `f64` - single and double precision floating points.
- `usize` - unsigned integer able to represent every address.
- `bool` - boolean.
- `uptr` - integer that represents a pointer.
- `dptr` - integer that represents a pointer difference.
- `s8` - string slice.
- `s16` - wide (16 bits) string slice.


## Macros

- `len(a)` - returns the length of the array a.
- `min(a, b)` - returns the minimum value between `a` and `b`.
- `max(a, b)` - returns the maximum value between `a` and `b`.
- `clamps(a, x, b)` - clamps between 'a' and 'b'.
- `assert(x)` - Ensures that x condition is true. 
    - The way this is implemented relies on __builtin_unreachable if available in order to obtain more performance. For debug builds, `-fsanitize=unreachable` and `-fsanitize-trap` for debug builds.
    - If __builtin_unreachable is unavaidable, the macro will null dereference if the assert condition isn't met and if `_DEBUG` was defined at compile time.
    - `HIDE_ASSERT` can be also defined at compile time to override the default behaviour. In this scenario, the assertion is not included in the final binary.

