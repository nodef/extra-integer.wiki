Gets bit parity of 32-bit integer ([parallel method]).
> For n-bit parity, use [parity].

```javascript
integer.bitParity(x);
// x: an integer
```

```javascript
const integer = require('extra-integer');

integer.bitParity(7);
// 1 (1,1,1 => 1)

integer.bitParity(8);
// 1 (1,0,0,0 => 1)

integer.bitParity(63);
// 0 (1,1,1,1,1,1 => 0)
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[parity]: https://github.com/nodef/extra-integer/wiki/parity
[parallel method]: http://graphics.stanford.edu/~seander/bithacks.html#ParityParallel
