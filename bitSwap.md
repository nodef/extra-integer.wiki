Swaps bit sequences in 32-bit integer ([xor method]).

```javascript
integer.bitSwap(x, i, j, n);
// x: an integer
// i: first bit index
// j: second bit index
// n: bit width
```

```javascript
const integer = require('extra-integer');

integer.bitSwap(6, 1, 0);
// 5 (110 => 101)

integer.bitSwap(0x1234, 8, 4, 4);
// 4900 (0x1234 => 0x1324)

integer.bitSwap(0x4AAB, 8, 0, 8);
// 43850 (0x4AAB => 0xAB4A)
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[xor method]: http://graphics.stanford.edu/~seander/bithacks.html#SwappingBitsXOR
