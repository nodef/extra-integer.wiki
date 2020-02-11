Gets index of first set bit from left of 32-bit integer ([mod37 method]).

```javascript
integer.bitScan(x);
// x: an integer
```

```javascript
const integer = require('extra-integer');

integer.bitScan(7);
// 0 (111 => 0)

integer.bitScan(12);
// 2 (1100 => 2)

integer.bitScan(64);
// 6 (1000000 => 6)
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[mod37 method]: http://graphics.stanford.edu/~seander/bithacks.html#ZerosOnRightModLookup
