Checks if value is [int32].
[:package:](https://www.npmjs.com/package/@extra-integer/is)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-integer)
[:running:](https://npm.runkit.com/@extra-integer/is)
[:vhs:](https://asciinema.org/a/319546)
[:moon:](https://www.npmjs.com/package/@extra-integer/is.min)
[:scroll:](https://unpkg.com/@extra-integer/is/)
[:newspaper:](https://nodef.github.io/extra-integer/)
[:blue_book:](https://github.com/nodef/extra-integer/wiki/)

<br>

```javascript
integer.is(v);
// v: a value
```

```javascript
const integer = require("extra-integer");

integer.is(95);
// true

integer.is(9.11e-31);
// false

integer.is("e");
// false
```

[int32]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Bitwise_Operators
