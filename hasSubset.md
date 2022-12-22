Check if ientries has a subset.

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [randomSubset], [subsets], [hasSubset].

<br>

```javascript
function hasSubset(x, y, fc, fm)
// x:  ientries
// y:  search subset
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
var y = [["b", 2], ["d", 4]];
ientries.hasSubset(x, y);
// → true

var y = [["b", -2], ["d", -4]];
ientries.hasSubset(x, y);
// → false

ientries.hasSubset(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// → true

ientries.hasSubset(x, y, null, v => Math.abs(v));
// → true
```

<br>
<br>


## References

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)


[has]: https://github.com/nodef/extra-ientries/wiki/has
[hasValue]: https://github.com/nodef/extra-ientries/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-ientries/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-ientries/wiki/hasSubset
[randomSubset]: https://github.com/nodef/extra-ientries/wiki/randomSubset
[subsets]: https://github.com/nodef/extra-ientries/wiki/subsets
[hasPath]: https://github.com/nodef/extra-ientries/wiki/hasPath
