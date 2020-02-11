[Sign extends] [variable bit-width integer] to 32-bit integer.

```javascript
integer.signExtend(x, n);
// x: variable bit-width integer
// n: bit width
```

```javascript
const integer = require('extra-integer');

integer.signExtend(15, 4);
// -1

integer.signExtend(3, 3);
// 3

integer.signExtend(4, 3);
// -4
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[Sign extends]: https://en.wikipedia.org/wiki/Sign_extension
[variable bit-width integer]: https://en.wikipedia.org/wiki/Variable-length_quantity