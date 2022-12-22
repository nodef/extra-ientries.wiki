Obtain ientries present in both ientries.

> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
function intersection(x, y, fc)
// x:  ientries
// y:  another ientries
// fc: combine function (a, b)
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
var y = [["b", 20], ["c", 30], ["e", 50]];
[...ientries.intersection(x, y)];
// → [ [ "b", 2 ], [ "c", 3 ] ]

[...ientries.intersection(x, y, (a, b) => b)];
// → [ [ "b", 20 ], [ "c", 30 ] ]
```

<br>
<br>


## References

- [Data.Set.intersection: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:intersection)
- [Set.intersection: Python](https://www.programiz.com/python-programming/methods/set/intersection)
- [_.intersection: lodash](https://lodash.com/docs/4.17.15#intersection)
- [_.intersectionBy: lodash](https://lodash.com/docs/4.17.15#intersectionBy)
- [_.intersectionWith: lodash](https://lodash.com/docs/4.17.15#intersectionWith)
- [Array.intersect: sugarjs](https://sugarjs.com/docs/#/Array/intersect)


[intersection]: https://github.com/nodef/extra-ientries/wiki/intersection
[union]: https://github.com/nodef/extra-ientries/wiki/union
[difference]: https://github.com/nodef/extra-ientries/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-ientries/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-ientries/wiki/isDisjoint
