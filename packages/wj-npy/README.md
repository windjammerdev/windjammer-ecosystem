# wj-npy

Read NumPy `.npy` arrays from byte slices. No file system access: pass bytes in, get the dtype, shape and values out.

- Reads format versions 1.0, 2.0 and 3.0.
- Dtypes: `<f4`, `<f8`, `<i4`, `<i8`, `<u2`, `|u1`, `<u1`, `|i1`, `<i1`, `|b1`.
- Refuses, with an `Err`: `fortran_order: True`, big-endian data, object, structured and other dtypes, a bad magic or version, a header length that runs past the data, a payload shorter or longer than the shape requires, and arrays above the caller's `max_bytes`. Nothing panics on bad bytes.
- The size limit is checked before the payload is copied, without integer overflow.

## API

```windjammer
pub struct Header { pub descr: string, pub fortran_order: bool, pub shape: Vec<int> }
pub struct NpyArray { pub dtype: string, pub shape: Vec<int>, pub data: Vec<u8> }

pub fn read(data: Vec<u8>, max_bytes: int) -> Result<NpyArray, string>
pub fn parse_header(text: string) -> Result<Header, string>
pub fn to_f32(array: NpyArray) -> Result<Vec<f32>, string>
pub fn to_f64(array: NpyArray) -> Result<Vec<f64>, string>
pub fn to_i64(array: NpyArray) -> Result<Vec<int>, string>
```

- `max_bytes` bounds the payload (element count times element size), not the whole file.
- `shape` is empty for a scalar, which holds one element. `data` is the raw little-endian payload in C order.
- `to_f32` takes `<f4`. `to_f64` takes `<f4` or `<f8`. `to_i64` takes the integer and boolean dtypes (booleans become 0 or 1). Other combinations are refused rather than rounded.
- `parse_header` reports what the header text says, including dtypes and orders that `read` refuses.

## Example

```windjammer
use std::fs
use wj_npy::read
use wj_npy::to_f64

fn main() {
    match fs.read("values.npy") {
        Ok(bytes) => match read(bytes, 1048576) {
            Ok(array) => match to_f64(array) {
                Ok(values) => println("${values.len()} values"),
                Err(e) => println(e),
            },
            Err(e) => println("not a readable .npy file: ${e}"),
        },
        Err(e) => println("read failed: ${e}"),
    }
}
```

## Layout

```
src/lib.wj
tests/npy_test.wj
```

## Build / test

```bash
cd packages/wj-npy
wj test --interpret
```

## License

MIT OR Apache-2.0
