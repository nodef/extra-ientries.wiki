Compare two ientries.

> Similar: [compare], [isEqual].

<br>

```javascript
function compare(x, y, fc, fm)
// x:  ientries
// y:  another ientries
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2]];
var y = [["a", 1], ["b", 2], ["c", 3]];
ientries.compare(x, y);
// → -1

var y = [["a", 1], ["b", 2]];
ientries.compare(x, y);
// → 0

var y = [["a", 1], ["b", -2]];
ientries.compare(x, y);
// → 1

ientries.compare(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// → 0

ientries.compare(x, y, null, v => Math.abs(v));
// → 0
```

<br>
<br>


## References

- [String.prototype.localeCompare: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
- [string::compare: cplusplus](http://www.cplusplus.com/reference/string/string/compare/)
- [String.Compare: .NET](https://docs.microsoft.com/en-us/dotnet/api/system.string.compare?view=netframework-4.8)


[compare]: https://github.com/nodef/extra-ientries/wiki/compare
[isEqual]: https://github.com/nodef/extra-ientries/wiki/isEqual
