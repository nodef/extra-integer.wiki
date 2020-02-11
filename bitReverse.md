Reverses all bits of 32-bit integer ([parallel method]).

```javascript
integer.bitReverse(x);
// x: an integer
```

```javascript
const integer = require('extra-integer');

integer.bitReverse(0xFFFF0000);
// 65535 (0xFFFF0000 => 0x0000FFFF)

integer.bitReverse(0x00AABBCC);
// 870143232 (0x00AABBCC => 0x33DD5500)

integer.bitReverse(0x1234);
// 742916096 (0x00001234 => 0x2C480000)
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[parallel method]: http://graphics.stanford.edu/~seander/bithacks.html#ReverseParallel
