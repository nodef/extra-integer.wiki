Checks if two values have equal sign.
[:package:](https://www.npmjs.com/package/@extra-integer/sign-equal)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-integer)
[:running:](https://npm.runkit.com/@extra-integer/sign-equal)
[:vhs:](https://asciinema.org/a/319553)
[:moon:](https://www.npmjs.com/package/@extra-integer/sign-equal.min)
[:scroll:](https://unpkg.com/@extra-integer/sign-equal/)
[:newspaper:](https://nodef.github.io/extra-integer/)
[:blue_book:](https://github.com/nodef/extra-integer/wiki/)

> Similar: [abs], [signEqual].

<br>

```javascript
integer.signEqual(x, y);
// x: first int32
// y: second int32
```

```javascript
const integer = require("extra-integer");

integer.signEqual(20, 12);
// true

integer.signEqual(20, -13);
// false

integer.signEqual(-21, -13);
// true
```

<br>
<br>


## References

- [XOR method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#DetectOppositeSigns)

[abs]: https://github.com/nodef/extra-integer/wiki/abs
[signEqual]: https://github.com/nodef/extra-integer/wiki/signEqual
