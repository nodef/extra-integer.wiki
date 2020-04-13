Checks if two values have equal sign.

```javascript
integer.signEqual(x, y);
// x: first int32
// y: second int32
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

- [XOR method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#DetectOppositeSigns)
