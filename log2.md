Gets [log-base-2] ([DeBruijn method]).

```javascript
integer.log2(x);
// x: an int32
```

```javascript
const integer = require('extra-integer');

integer.log2(64);
// 6

integer.log2(31);
// 4

integer.log2(1);
// 0
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[log-base-2]: https://en.wikipedia.org/wiki/Binary_logarithm
[DeBruijn method]: https://graphics.stanford.edu/~seander/bithacks.html#IntegerLogDeBruijn
