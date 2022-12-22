Check if nested ientries has a path.

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [hasPath], [getPath].

<br>

```javascript
function hasPath(x, p)
// x: nested ientries
// p: search path
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 2], ["b", 4], ["c", 6]];
var y = [["x", x], ["e", 10], ["f", 12]];
ientries.hasPath(y, ["e"]);
// → true

ientries.hasPath(y, ["x", "b"]);
// → true

ientries.hasPath(y, ["x", "b", "c"]);
// → false
```

<br>
<br>


## References

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)


[has]: https://github.com/nodef/extra-ientries/wiki/has
[hasValue]: https://github.com/nodef/extra-ientries/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-ientries/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-ientries/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-ientries/wiki/hasPath
[getPath]: https://github.com/nodef/extra-ientries/wiki/getPath
