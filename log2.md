Finds [log-base-2].

> Alternatives: [log2], [log10].<br>
> Similar: [log2], [pow2], [isPow2], [nextPow2], [prevPow2].

<br>

```javascript
log2(x)
// x: an int32
```

<br>

```javascript
const xinteger = require('extra-integer');


xinteger.log2(64);
// → 6

xinteger.log2(31);
// → 4

xinteger.log2(1);
// → 0
```

<br>
<br>


## References

- [DeBruijn method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#IntegerLogDeBruijn)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)

[log-base-2]: https://en.wikipedia.org/wiki/Binary_logarithm
[log2]: https://github.com/nodef/extra-integer/wiki/log2
[log10]: https://github.com/nodef/extra-integer/wiki/log10
[pow2]: https://github.com/nodef/extra-integer/wiki/pow2
[isPow2]: https://github.com/nodef/extra-integer/wiki/isPow2
[nextPow2]: https://github.com/nodef/extra-integer/wiki/nextPow2
[prevPow2]: https://github.com/nodef/extra-integer/wiki/prevPow2
