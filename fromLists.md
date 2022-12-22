Convert lists to ientries.

<br>

```javascript
function fromLists(x)
// x: lists, i.e. [keys, values]
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", "b", "c"], [1, 2, 3]];
[...ientries.fromLists(x)];
// → [ [ "a", 1 ], [ "b", 2 ], [ "c", 3 ] ]
```

<br>
<br>


## References

- [Array.prototype.ientries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/ientries)
