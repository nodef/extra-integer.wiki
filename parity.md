Gets n-bit [parity] of 32-bit integer.
> For 1-bit parity [bitParity] is faster.

```javascript
integer.parity(x, n);
// x: an integer
// n: number of bits (1)
```

```javascript
const integer = require('extra-integer');

integer.parity(7, 1);
// 1 (1,1,1 => 1)

integer.parity(8, 2);
// 2 (10,00 => 10)

integer.parity(63, 4);
// 12 (11,1111 => 1100)
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[parity]: https://en.wikipedia.org/wiki/Parity_bit
[bitParity]: https://github.com/nodef/extra-integer/wiki/bitParity
