Gets a bit of 32-bit integer (right-shift method).

```javascript
integer.bitGet(x, i);
// x: an integer
// n: bit index
```

```javascript
const integer = require('extra-integer');

integer.bitGet(6, 0);
// 0 (110,0 => 0)

integer.bitGet(6, 1);
// 1 (110,1 => 1)

integer.bitGet(6, 2);
// 1 (110,2 => 1)
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)
