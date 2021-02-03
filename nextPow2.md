Gets next [power-of-2]. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [log2], [pow2], [isPow2], [nextPow2], [prevPow2].

<br>

```javascript
integer.nextPow2(x);
// x: an int32
```

```javascript
const integer = require("extra-integer");

integer.nextPow2(63);
// 64

integer.nextPow2(128);
// 128

integer.nextPow2(1);
// 1

<br>
<br>


## References

- [Bit-shift method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#RoundUpPowerOf2)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)

[power-of-2]: https://en.wikipedia.org/wiki/Power_of_two
[:running:]: https://npm.runkit.com/@extra-integer/next-pow2
[:package:]: https://www.npmjs.com/package/@extra-integer/next-pow2
[:moon:]: https://www.npmjs.com/package/@extra-integer/next-pow2.min
[:vhs:]: https://asciinema.org/a/319550
[:ledger:]: https://unpkg.com/@extra-integer/next-pow2/
[log2]: https://github.com/nodef/extra-integer/wiki/log2
[pow2]: https://github.com/nodef/extra-integer/wiki/pow2
[isPow2]: https://github.com/nodef/extra-integer/wiki/isPow2
[nextPow2]: https://github.com/nodef/extra-integer/wiki/nextPow2
[prevPow2]: https://github.com/nodef/extra-integer/wiki/prevPow2
