Gets next [power-of-2] of 32-bit integer ([bit-shift method]).

```javascript
integer.nextPow2(x);
// x: an integer
```

```javascript
const integer = require('extra-integer');

integer.nextPow2(63);
// 64

integer.nextPow2(128);
// 128

integer.nextPow2(1);
// 1
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[power-of-2]: https://en.wikipedia.org/wiki/Power_of_two
[bit-shift method]: https://graphics.stanford.edu/~seander/bithacks.html#RoundUpPowerOf2