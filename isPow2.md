Checks if value is a [power-of-2]. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [log2], [pow2], [isPow2], [nextPow2], [prevPow2].

<br>

```javascript
integer.isPow2(x);
// x: an int32
```

```javascript
const integer = require("extra-integer");

integer.isPow2(1024);
// true

integer.isPow2(63);
// false

integer.isPow2(1);
// true

<br>
<br>


## References

- [Decrement method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#DetermineIfPowerOf2)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)

[power-of-2]: https://en.wikipedia.org/wiki/Power_of_two
[:running:]: https://npm.runkit.com/@extra-integer/is-pow2
[:package:]: https://www.npmjs.com/package/@extra-integer/is-pow2
[:moon:]: https://www.npmjs.com/package/@extra-integer/is-pow2.min
[:vhs:]: https://asciinema.org/a/319547
[:ledger:]: https://unpkg.com/@extra-integer/is-pow2/
[log2]: https://github.com/nodef/extra-integer/wiki/log2
[pow2]: https://github.com/nodef/extra-integer/wiki/pow2
[isPow2]: https://github.com/nodef/extra-integer/wiki/isPow2
[nextPow2]: https://github.com/nodef/extra-integer/wiki/nextPow2
[prevPow2]: https://github.com/nodef/extra-integer/wiki/prevPow2
