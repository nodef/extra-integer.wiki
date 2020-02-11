Gets a bit of 32-bit integer (right-shift method).

```javascript
integer.bitGet(x, i);
// x: an integer
// n: bit index
```

```javascript
const integer = require('extra-integer');

integer.bitGet(5, 0);
// 1 (101,0 => 1)

integer.bitGet(5, 1);
// 0 (101,1 => 0)

integer.bitGet(5, 2);
// 1 (101,2 => 1)
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)
