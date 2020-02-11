Checks if two 32-bit integers have equal sign ([xor method]).

```javascript
integer.signEqual(x, y);
// x: first integer
// y: second integer
```

```javascript
const integer = require('extra-integer');

integer.signEqual(20, 12);
// true

integer.signEqual(20, -13);
// false

integer.signEqual(-21, -13);
// true
```

### references

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[xor method]: https://graphics.stanford.edu/~seander/bithacks.html#DetectOppositeSigns