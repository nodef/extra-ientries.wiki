Append ientries from all ientries, preferring last.

<br>

```javascript
function concat(...xs)
// xs: all ientries
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2]];
var y = [["c", 3], ["d", 4]];
[...ientries.concat(x, y)];
// → [ [ "a", 1 ], [ "b", 2 ], [ "c", 3 ], [ "d", 4 ] ]

var z = [["d", 40], ["e", 50]];
[...ientries.concat(x, y, z)];
// → [ [ "a", 1 ], [ "b", 2 ], [ "c", 3 ], [ "d", 40 ], [ "e", 50 ] ]
```

<br>
<br>


## References

- [Array.prototype.concat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat)
- [Array.add: sugarjs](https://sugarjs.com/docs/#/Array/add)
