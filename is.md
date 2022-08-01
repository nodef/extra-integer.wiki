Checks if value is [int32].

<br>

```javascript
is(v)
// v: a value
```

<br>

```javascript
const xinteger = require('extra-integer');


xinteger.is(95);
// → true

xinteger.is(9.11e-31);
// → false

xinteger.is("e");
// → false
```

[int32]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Bitwise_Operators
