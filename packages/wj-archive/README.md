# wj-archive

Tar and zip as byte vectors. Write an archive from a list of entries, or read one back, with no files, processes or temporary directories involved. Reading is safe by default: names that escape the extraction root are rejected, declared sizes are capped, and zip CRCs are verified.

```windjammer
use wj_archive::entry::file
use wj_archive::entry::dir
use wj_archive::zip
use wj_archive::bytes::utf8

let bytes = zip::write([dir("docs"), file("docs/a.txt", utf8("hi"))])?
let entries = zip::read(bytes)?
```

## API

- `entry`: `Entry`, `file`, `dir`, `is_safe_path`, `DEFAULT_MAX_TOTAL`
- `tar::write` (ustar, long names split into prefix), `tar::read` (ustar, GNU long names, PAX `path` and `size`)
- `zip::write` (stored), `zip::read` (stored and deflated, UTF-8 names, DOS timestamps)
- `zip::list(bytes)` returns a `ZipEntryInfo` per entry (`name`, `method`, `compressed_size`, `uncompressed_size`, `crc32`, `local_header_offset`, `is_dir`) from the central directory alone, inflating nothing
- `zip::read_entry(bytes, name, max_bytes)` returns one entry's data
- `inflate::inflate` (raw DEFLATE, written in Windjammer), `bytes::crc32`
- `read_limited(bytes, max_total)` on both formats; zip totals the declared sizes and refuses before inflating anything

## One entry at a time

To read one array from a large `.npz` without inflating the whole archive:

```windjammer
use wj_archive::zip

let infos = zip::list(bytes)?
let array = zip::read_entry(bytes, "weights.npy", 16777216)?
```

`read_entry` refuses an entry that declares more than `max_bytes` before allocating anything for it. It also refuses a local header that disagrees with the central directory, data longer or shorter than declared, a CRC-32 mismatch and a missing name. If a name repeats, the last entry wins, as in Python's `zipfile`.

Output matches Python's `tarfile` and `zipfile` byte for byte; both readers read Python's ustar, PAX, GNU and deflated archives. Not supported: zip64, encryption, symlinks and devices in tar.

## Layout

```
src/{entry,bytes,inflate,tar,zip}.wj
tests/
```

## Build / test

```bash
cd packages/wj-archive
wj test --interpret
wj test
```
