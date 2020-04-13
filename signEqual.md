Checks if two values have equal sign (xor method). [:running:] [:vhs:] [:package:] [:moon:]

```javascript
integer.signEqual(x, y);
// x: first int32
// y: second int32
```

```javascript
const integer = require('extra-integer');

integer.signEqual(20, 12);
// true

integer.signEqual(20, -13);
// false

integer.signEqual(-21, -13);
// true
```

### references

- [XOR method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#DetectOppositeSigns)
[:running:]: https://npm.runkit.com/@extra-integer/sign-equal
[:vhs:]: https://asciinema.org/a/319529
[:package:]: https://www.npmjs.com/package/@extra-integer/sign-equal
[:moon:]: https://www.npmjs.com/package/@extra-integer/sign-equal.min
