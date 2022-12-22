Obtain ientries not present in another ientries.

> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
function difference(x, y)
// x: ientries
// y: another ientries
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4], ["e", 5]];
var y = [["b", 2], ["d", 4]];
[...ientries.difference(x, y)];
// → [ [ "a", 1 ], [ "c", 3 ], [ "e", 5 ] ]

var y = [["b", -2], ["d", -4]];
[...ientries.difference(x, y)];
// → [ [ "a", 1 ], [ "c", 3 ], [ "e", 5 ] ]
```

<br>
<br>


## References

- [Data.List.\\: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference: Python](https://www.programiz.com/python-programming/methods/set/difference)
- [_.difference: lodash](https://lodash.com/docs/4.17.15#difference)
- [_.differenceBy: lodash](https://lodash.com/docs/4.17.15#differenceBy)
- [_.differenceWith: lodash](https://lodash.com/docs/4.17.15#differenceWith)
- [Array.remove: sugarjs](https://sugarjs.com/docs/#/Array/remove)


[difference]: https://github.com/nodef/extra-ientries/wiki/difference
[union]: https://github.com/nodef/extra-ientries/wiki/union
[intersection]: https://github.com/nodef/extra-ientries/wiki/intersection
[symmetricDifference]: https://github.com/nodef/extra-ientries/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-ientries/wiki/isDisjoint
