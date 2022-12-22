Discard first n values only.

> Similar: [take], [drop].

<br>

```javascript
function drop(x, n?)
// x: an iterable
// n: number of values [1]
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4], ["e", 5]];
[...ientries.drop(x, 2)];
// → [ [ "c", 3 ], [ "d", 4 ], [ "e", 5 ] ]

[...ientries.drop(x, 3)];
// → [ [ "d", 4 ], [ "e", 5 ] ]
```

<br>
<br>


## References

- [Data.List.drop: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:drop)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.drop: lodash](https://lodash.com/docs/4.17.15#drop)


[drop]: https://github.com/nodef/extra-ientries/wiki/drop
[take]: https://github.com/nodef/extra-ientries/wiki/take
