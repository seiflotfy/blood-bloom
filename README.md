# blood-bloom

Bloom filters for [Blood](https://github.com/anomalyco/blood), built on `blood-bitset`.

This is a port of the Go library [bits-and-blooms/bloom](https://github.com/bits-and-blooms/bloom), at commit `3649586`. The design, the algorithms, and many of the tests and benchmarks come from that project. This port is not affiliated with it.

## Example

```blood
namespace example

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    // Room for 1,000 keys, with about 1% false positives.
    let seen = bloom.BloomFilter.new_with_estimates(1000, 0.01)
    seen.add("ada")
    std.sys.Stdio.write_out("ada: ${seen.test("ada")}, bo: ${seen.test("bo")}\n")?
}
```

This prints:

```text
ada: true, bo: false
```

A Bloom filter never misses a key you added, but it can report one you didn't.

## Compatibility with Go

Functions have Go's names in snake case, so `TestAndAdd` is `test_and_add`. A filter sets the same bits as in Go, and the binary and JSON formats are the same, so each side can read what the other writes.

These parts differ:

- `add` returns nothing, so calls can't be chained.
- `Equal` and `Copy` are `==` and `.clone()`.
- A key can be a `str`, so the `String` variants aren't needed.
- To use another byte order or base64 alphabet, pass a `bitset.Format` to the functions ending in `_with`.
- Reading and writing use bytes in memory, not streams.
- `GobEncode` is left out. Use `marshal_binary`, which returns the same data.

## License

The Go library is BSD licensed. Its license, and that of the murmur3 code it builds on, are in [LICENSE-go-bloom](LICENSE-go-bloom).
