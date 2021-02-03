Gets [log-base-2]. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [log2], [log10].<br>
> Similar: [log2], [pow2], [isPow2], [nextPow2], [prevPow2].

<br>

```javascript
integer.log2(x);
// x: an int32
```

```javascript
const integer = require("extra-integer");

integer.log2(64);
// 6

integer.log2(31);
// 4

integer.log2(1);
// 0

<br>
<br>


## References

- [DeBruijn method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#IntegerLogDeBruijn)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)

[log-base-2]: https://en.wikipedia.org/wiki/Binary_logarithm
[:running:]: https://npm.runkit.com/@extra-integer/log2
[:package:]: https://www.npmjs.com/package/@extra-integer/log2
[:moon:]: https://www.npmjs.com/package/@extra-integer/log2.min
[:vhs:]: https://asciinema.org/a/319549
[:ledger:]: https://unpkg.com/@extra-integer/log2/
[log2]: https://github.com/nodef/extra-integer/wiki/log2
[log10]: https://github.com/nodef/extra-integer/wiki/log10
[pow2]: https://github.com/nodef/extra-integer/wiki/pow2
[isPow2]: https://github.com/nodef/extra-integer/wiki/isPow2
[nextPow2]: https://github.com/nodef/extra-integer/wiki/nextPow2
[prevPow2]: https://github.com/nodef/extra-integer/wiki/prevPow2
