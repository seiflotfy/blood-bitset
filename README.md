# blood-bitset

Growable bitsets for [Blood](https://github.com/anomalyco/blood).

This is a port of the Go library [bits-and-blooms/bitset](https://github.com/bits-and-blooms/bitset), at commit `ec8b6c0`. The design, the algorithms, and most of the tests and benchmarks come from that project. This port is not affiliated with it.

For Bloom filters, see `blood-bloom`, which is built on this package.

## Example

```blood
namespace example

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    let bits = bitset.BitSet.new(0)
    bits.set(3)
    bits.set_range(10, 13)
    std.sys.Stdio.write_out("$bits has ${bits.count()} bits set\n")?
}
```

This prints:

```text
{3,10,11,12} has 4 bits set
```

A bitset grows when you set a bit past its end.

## Compatibility with Go

Functions have Go's names in snake case, so `NextSet` is `next_set`. The binary and JSON formats are the same, so each side can read what the other writes.

These parts differ:

- Setters return nothing, so calls can't be chained.
- `Equal`, `Clone`, `Copy` and `String` are `==`, `.clone()`, `copy_to` and `"$b"`.
- Instead of the global `LittleEndian()` and `Base64StdEncoding()`, pass a `Format` to the functions ending in `_with`.
- Reading and writing use bytes in memory, not streams.
- `from_with_length` and `deposit_to` clear any bits past the length. Go keeps them.
- `BitSet.new` traps if the size can't be allocated. Go returns an empty set.
- `dump_as_bits` on an empty set always gives an empty string. Go gives `.` for one that was never allocated.
- `Bytes` is left out. Use `words`, which returns the same data.

## License

The Go library is BSD licensed. Its license is in [LICENSE-go-bitset](LICENSE-go-bitset).
