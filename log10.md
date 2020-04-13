Gets [log-base-10].

```javascript
integer.log10(x);
// x: an int32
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

- [Log2 method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#IntegerLog10)

[log-base-10]: https://en.wikipedia.org/wiki/Common_logarithm
