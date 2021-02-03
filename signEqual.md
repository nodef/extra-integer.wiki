Checks if two values have equal sign. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [abs], [signEqual].

<br>

```javascript
integer.signEqual(x, y);
// x: first int32
// y: second int32
```

```javascript
const integer = require("extra-integer");

integer.signEqual(20, 12);
// true

integer.signEqual(20, -13);
// false

integer.signEqual(-21, -13);
// true

<br>
<br>


## References

- [XOR method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#DetectOppositeSigns)

[:running:]: https://npm.runkit.com/@extra-integer/sign-equal
[:package:]: https://www.npmjs.com/package/@extra-integer/sign-equal
[:moon:]: https://www.npmjs.com/package/@extra-integer/sign-equal.min
[:vhs:]: https://asciinema.org/a/319553
[:ledger:]: https://unpkg.com/@extra-integer/sign-equal/
[abs]: https://github.com/nodef/extra-integer/wiki/abs
[signEqual]: https://github.com/nodef/extra-integer/wiki/signEqual
