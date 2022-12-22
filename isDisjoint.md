Check if ientries have no common keys.

> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
function isDisjoint(x, y)
// x: ientries
// y: another ientries
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3]];
var y = [["c", 3], ["d", 4]];
ientries.isDisjoint(x, y);
// → false

var y = [["d", 4]];
ientries.isDisjoint(x, y);
// → true
```

<br>
<br>


## References

- [Data.Set.disjoint: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:disjoint)
- [Set.isdisjoint: Python](https://www.programiz.com/python-programming/methods/set/isdisjoint)


[union]: https://github.com/nodef/extra-ientries/wiki/union
[intersection]: https://github.com/nodef/extra-ientries/wiki/intersection
[difference]: https://github.com/nodef/extra-ientries/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-ientries/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-ientries/wiki/isDisjoint
