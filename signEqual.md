Checks if two values have equal sign.

> Similar: [abs], [signEqual].

<br>

```javascript
signEqual(x, y)
// x: first int32
// y: second int32
```

<br>

```javascript
const xinteger = require('extra-integer');


xinteger.signEqual(20, 12);
// → true

xinteger.signEqual(20, -13);
// → false

xinteger.signEqual(-21, -13);
// → true
```

<br>
<br>


## References

- [XOR method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#DetectOppositeSigns)

[abs]: https://github.com/nodef/extra-integer/wiki/abs
[signEqual]: https://github.com/nodef/extra-integer/wiki/signEqual
