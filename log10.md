Gets [log-base-10] of 32-bit integer ([log2 method]).

```javascript
integer.log10(x);
// x: an integer
```

```javascript
const integer = require('extra-integer');

integer.log10(10000);
// 4

integer.log10(999);
// 2

integer.log10(1);
// 0
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[log-base-10]: https://en.wikipedia.org/wiki/Common_logarithm
[log2 method]: https://graphics.stanford.edu/~seander/bithacks.html#IntegerLog10