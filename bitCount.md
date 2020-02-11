Counts bits set in 32-bit integer ([parallel method]).

```javascript
integer.bitCount(x);
// x: an integer
```

```javascript
const integer = require('extra-integer');

integer.bitCount(7);
// 3 (111 => 3)

integer.bitCount(12);
// 2 (1100 => 2)

integer.bitCount(63);
// 6 (111111 => 6)
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[parallel method]: http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetParallel
