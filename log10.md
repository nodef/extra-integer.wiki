Finds [log-base-10].

> Alternatives: [log2], [log10].<br>
> Similar: [log2], [pow2], [isPow2], [nextPow2], [prevPow2].

<br>

```javascript
log10(x)
// x: an int32
```

<br>

```javascript
const xinteger = require('extra-integer');


xinteger.log10(10000);
// → 4

xinteger.log10(999);
// → 2

xinteger.log10(1);
// → 0
```

<br>
<br>


## References

- [Log2 method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#IntegerLog10)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)

[log-base-10]: https://en.wikipedia.org/wiki/Common_logarithm
[log2]: https://github.com/nodef/extra-integer/wiki/log2
[log10]: https://github.com/nodef/extra-integer/wiki/log10
[pow2]: https://github.com/nodef/extra-integer/wiki/pow2
[isPow2]: https://github.com/nodef/extra-integer/wiki/isPow2
[nextPow2]: https://github.com/nodef/extra-integer/wiki/nextPow2
[prevPow2]: https://github.com/nodef/extra-integer/wiki/prevPow2
