Gets [absolute value] ([xor method]).

```javascript
integer.abs(x);
// x: an int32
```

```javascript
const integer = require('extra-integer');

integer.abs(-92);
// 92

integer.abs(61);
// 61

integer.abs(-68);
// 68
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[absolute value]: https://en.wikipedia.org/wiki/Absolute_value
[xor method]: https://graphics.stanford.edu/~seander/bithacks.html#IntegerAbs
