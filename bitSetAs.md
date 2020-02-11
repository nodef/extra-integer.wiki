Sets bits of 32-bit integer, as per mask (not method).

```javascript
integer.bitSetAs(x, m, f);
// x: an integer
// n: bit index
// f: bit value (1)
```

```javascript
const integer = require('extra-integer');

integer.bitSet(6, 0, 1);
// 7 (110,0,1 => 111)

integer.bitSet(6, 2, 1);
// 6 (110,2,1 => 110)

integer.bitSet(6, 2, 0);
// 2 (110,2,0 => 010)
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)
