Finds previous [power-of-2].

> Similar: [log2], [pow2], [isPow2], [nextPow2], [prevPow2].

<br>

```javascript
prevPow2(x)
// x: an int32
```

<br>

```javascript
const xinteger = require('extra-integer');


xinteger.prevPow2(63);
// → 32

xinteger.prevPow2(128);
// → 128

xinteger.prevPow2(1);
// → 1
```

<br>
<br>


## References

- [Bit-shift method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#RoundUpPowerOf2)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)

[power-of-2]: https://en.wikipedia.org/wiki/Power_of_two
[log2]: https://github.com/nodef/extra-integer/wiki/log2
[pow2]: https://github.com/nodef/extra-integer/wiki/pow2
[isPow2]: https://github.com/nodef/extra-integer/wiki/isPow2
[nextPow2]: https://github.com/nodef/extra-integer/wiki/nextPow2
[prevPow2]: https://github.com/nodef/extra-integer/wiki/prevPow2
