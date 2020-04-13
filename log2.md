Gets [log-base-2].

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

- [DeBruijn method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#IntegerLogDeBruijn)

[log-base-2]: https://en.wikipedia.org/wiki/Binary_logarithm
