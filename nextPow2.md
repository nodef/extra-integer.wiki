Gets next [power-of-2].

```javascript
integer.nextPow2(x);
// x: an int32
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

- [Bit-shift method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#RoundUpPowerOf2)

[power-of-2]: https://en.wikipedia.org/wiki/Power_of_two
