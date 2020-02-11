Interleaves bits of two 16-bit integers to form 32-bit integer ([binary magic method]).

```javascript
integer.bitInterleave(x, y);
// x: first 16-bit integer
// y: second 16-bit integer
```

```javascript
const integer = require('extra-integer');

integer.bitInterleave(0x0000, 0xFFFF);
// 1431655765 (0x55555555)

integer.bitInterleave(0x1234, 0x1234);
// 51121968 (0x030C0F30)

integer.bitInterleave(0x1234, 0x4321);
// 302845473 (0x120D0E21)
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[binary magic method]: http://graphics.stanford.edu/~seander/bithacks.html#InterleaveBMN
