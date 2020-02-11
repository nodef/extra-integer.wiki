Checks if value is [32-bit integer].

```javascript
integer.is(value);
value: a value
// --> true if 32-bit integer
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

[32-bit integer]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Bitwise_Operators