# garter

Whole numbers in LEB128 for Rattle: the variable-length form in which WebAssembly and DWARF write them. A small number takes
one byte, and a `u64` at most ten.

```rattle
let mut out = Vec::new();
garter::write_u64(300, &mut out);               // out is [0xac, 0x02]
let read = garter::read_u64(&out);              // Ok((300, 2)): the number, and how many bytes it has
```

| | |
|---|---|
| `write_u64(value, &mut out)` | adds the number to `out`, in as few bytes as it can have |
| `read_u64(bytes)` | gives the number at the start of `bytes` and its length, and looks at nothing after it |
| `ReadError::CutOff` | the bytes end before the number does |
| `ReadError::TooLong` | the number has more than ten bytes, or does not fit in a `u64` |

`read_u64` takes a number that has more bytes than it needs, such as `[0x80, 0x00]` for 0, as both formats do.

## What is proved

- Both functions end, never panic, and do exactly what the model in `garter/specs/Leb128.antt` says.
- Reading what was written for a `u64` gives back that number and its length, whatever bytes follow (`read-written` in
  `garter/lemmas/Roundtrip.antt`).
- No bytes that read as a number are fewer than those that `write_u64` writes for it (`written-shortest` in
  `garter/lemmas/Shortest.antt`).

## Build it

You need x86-64 Linux, gcc, [Bazelisk](https://bazel.build/install/bazelisk) as `bazel`, and the Rattle compiler, built from
[its source](https://github.com/anthropics/rattle) at commit `3237c1496bb7566637d2bacf51c67d8c984d4e56` as
`rattle/README.md` there says. That takes some hours, once. Then, in a clone of this repository, link the folder `rattle` of that
checkout and build:

```sh
mkdir .cache
ln -s /path/to/checkout/rattle .cache/rattle
bazel test //...
```

This checks every proof and runs the tests. The first run also checks the proofs of Rattle's own library. Options of your own, such as `build --jobs=4`, go
in `user.bazelrc`.

Rattle is an experimental research language. A proof checked by it is no guarantee of production safety.

## License

Apache-2.0
