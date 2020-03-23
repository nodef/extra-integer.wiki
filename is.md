Checks if value is [int32].

```javascript
integer.is(x);
// x: a value
```

```javascript
const integer = require('extra-integer');

integer.is(95);
// true

integer.is(9.11e-31);
// false

integer.is('e');
// false
```

[int32]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Bitwise_Operators
