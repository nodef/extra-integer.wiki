Checks if value is a [power-of-2].

```javascript
integer.isPow2(x);
// x: an int32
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

- [Decrement method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#DetermineIfPowerOf2)

[power-of-2]: https://en.wikipedia.org/wiki/Power_of_two
