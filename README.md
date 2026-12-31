# blood-bitset

A growable bitset for [Blood](https://github.com/anomalyco/blood).

## Try it

1. Make a project: `blood new app && cd app`
2. Add the package: `blood pkg add github:seiflotfy/blood-bitset@v0.1.2 --name bitset`
3. Replace `main.blood` with this:

   ```blood
   namespace app

   pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
       let bits = bitset.BitSet.new(0)
       bits.set(3)
       bits.set_range(10, 13)
       std.sys.Stdio.write_out("$bits has ${bits.count()} bits set\n")?
   }
   ```

4. Run it: `blood run app.main`

You should see:

```text
{3,10,11,12} has 4 bits set
```

The set started with no room and grew to fit bit 12.

## Common calls

| To | Call |
|---|---|
| Change or read a bit | `bits.set(7)`, `bits.clear(7)`, `bits.test(7)` |
| Count the set bits | `bits.count()` |
| Visit each set bit | `bits.each_set { i => out.push(i) }` |
| Combine two sets | `a.union(b)`, `a.intersection(b)`, `a.difference(b)` |
| Save and load | `bits.marshal_binary()`, `bits.unmarshal_binary(bytes)?` |

For the full list, run `blood map --docs 'bitset.*'`.

## Speed

| Benchmark | Time |
|---|---|
| Count 100,000 bits | 159 ns |
| Count a union of 65,536 bits | 130 ns |
| Flip 100,000 bits | 171 ns |
| Walk 1 million set bits, 100 apart | 1.9 ms |
| `rank(50)` | 1.1 ns |

These are the best of three runs on an Apple M4 with Blood 0.0.19. For your own numbers, run `blood bench` in a checkout of this repo.

## Good to know

- Write one call per line. Setters return nothing, so they don't chain.
- `==` compares two sets, `.clone()` copies one and `"$bits"` shows it.
- `BitSet.new` traps when the size can't be allocated.
- `from_with_length` and `deposit_to` clear bits past the length.
- Saving and loading use bytes in memory, not streams.
- The binary and JSON formats are those of [bits-and-blooms/bitset](https://github.com/bits-and-blooms/bitset), so each library can read what the other writes.
- For another byte order or base64 alphabet, pass a `Format` to the functions ending in `_with`.
- To tell read errors apart, match on `ReadError`. `unmarshal_json` fails with `std.json.Bad` instead, and keeps the old contents.

## Credit and license

This library is based on [bits-and-blooms/bitset](https://github.com/bits-and-blooms/bitset) by Will Fitzgerald, Daniel Lemire and others. They don't maintain this version, so report problems here.

It is BSD licensed, see [LICENSE](LICENSE).
