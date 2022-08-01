Checks if value is a [power-of-2].

> Similar: [log2], [pow2], [isPow2], [nextPow2], [prevPow2].

<br>

```javascript
isPow2(x)
// x: an int32
```

<br>

```javascript
const xinteger = require('extra-integer');


xinteger.isPow2(1024);
// → true

xinteger.isPow2(63);
// → false

xinteger.isPow2(1);
// → true
```

<br>
<br>


## References

- [Decrement method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#DetermineIfPowerOf2)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)

[power-of-2]: https://en.wikipedia.org/wiki/Power_of_two
[log2]: https://github.com/nodef/extra-integer/wiki/log2
[pow2]: https://github.com/nodef/extra-integer/wiki/pow2
[isPow2]: https://github.com/nodef/extra-integer/wiki/isPow2
[nextPow2]: https://github.com/nodef/extra-integer/wiki/nextPow2
[prevPow2]: https://github.com/nodef/extra-integer/wiki/prevPow2
