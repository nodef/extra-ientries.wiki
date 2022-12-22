Check if ientries has an entry.

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [randomEntry], [hasEntry].

<br>

```javascript
function hasEntry(x, e, fc, fm)
// x:  ientries
// e:  search entry ([k, v])
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", -3]];
ientries.hasEntry(x, ["c", 3]);
// → false

ientries.hasEntry(x, ["c", 3], (a, b) => Math.abs(a) - Math.abs(b));
// → true

ientries.hasEntry(x, ["c", 3], null, v => Math.abs(v));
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
[randomEntry]: https://github.com/nodef/extra-ientries/wiki/randomEntry
[hasPath]: https://github.com/nodef/extra-ientries/wiki/hasPath
