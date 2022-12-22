Join ientries together into a string.

<br>

```javascript
function join(x, sep, asc)
// x:   ientries
// sep: separator [,]
// asc: associator [=]
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3]];
ientries.join(x);
// → "a=1,b=2,c=3"

ientries.join(x, ", ", " => ");
// → "a => 1, b => 2, c => 3"
```

<br>
<br>


## References

- [Array.prototype.join: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)
