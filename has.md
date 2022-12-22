Check if ientries has a key.

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [randomKey], [keys], [has].

<br>

```javascript
function has(x, k)
// x: ientries
// k: search key
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", -3]];
ientries.has(x, "d");
// → false

ientries.has(x, "c");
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
[randomKey]: https://github.com/nodef/extra-ientries/wiki/randomKey
[keys]: https://github.com/nodef/extra-ientries/wiki/keys
[hasPath]: https://github.com/nodef/extra-ientries/wiki/hasPath
