Check if ientries has a value.

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [randomValue], [values], [hasValue].

<br>

```javascript
function hasValue(x, v, fc, fm)
// x:  ientries
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", -3]];
ientries.hasValue(x, 3);
// → false

ientries.hasValue(x, 3, (a, b) => Math.abs(a) - Math.abs(b));
// → true

ientries.hasValue(x, 3, null, v => Math.abs(v));
// → true
```

<br>
<br>


## References

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)


[has]: https://github.com/nodef/extra-ientries/wiki/has
[hasValue]: https://github.com/nodef/extra-ientries/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-ientries/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-ientries/wiki/hasSubset
[randomValue]: https://github.com/nodef/extra-ientries/wiki/randomValue
[values]: https://github.com/nodef/extra-ientries/wiki/values
[hasPath]: https://github.com/nodef/extra-ientries/wiki/hasPath
