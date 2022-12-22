Check if two ientries are equal.

> Similar: [compare], [isEqual].

<br>

```javascript
function isEqual(x, y, fc, fm)
// x:  ientries
// y:  another ientries
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2]];
var y = [["a", 1], ["b", 2]];
ientries.isEqual(x, y);
// → true

var y = [["a", 11], ["b", 12]];
ientries.isEqual(x, y);
// → false

ientries.isEqual(x, y, (a, b) => (a % 10) - (b % 10));
// → true

ientries.isEqual(x, y, null, v => v % 10);
// → true
```

<br>
<br>


## References

- [Array.isEqual: sugarjs](https://sugarjs.com/docs/#/Array/isEqual)
- [is-arrays-equal: @teaegg](https://www.npmjs.com/package/is-arrays-equal)
- [shallow-equal: @moroshko](https://www.npmjs.com/package/shallow-equal)


[compare]: https://github.com/nodef/extra-ientries/wiki/compare
[isEqual]: https://github.com/nodef/extra-ientries/wiki/isEqual
