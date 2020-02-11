Checks if 32-bit integer is a [power-of-2] ([decrement method]).

```javascript
integer.isPow2(x);
// x: an integer
```

```javascript
const integer = require('extra-integer');

integer.isPow2(1024);
// true

integer.isPow2(63);
// false

integer.isPow2(1);
// true
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[power-of-2]: https://en.wikipedia.org/wiki/Power_of_two
[decrement method]: https://graphics.stanford.edu/~seander/bithacks.html#DetermineIfPowerOf2