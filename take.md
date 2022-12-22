Keep first n values only.

> Similar: [take], [drop].

<br>

```javascript
function take(x, n?)
// x: an iterable
// n: number of values [1]
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
[...ientries.take(x, 2)];
// → [ [ "a", 1 ], [ "b", 2 ] ]

[...ientries.take(x, 3)];
// → [ [ "a", 1 ], [ "b", 2 ], [ "c", 3 ] ]
```

<br>
<br>


## References

- [Data.List.take: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:take)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.take: lodash](https://lodash.com/docs/4.17.15#take)
- [Array.to: sugarjs](https://sugarjs.com/docs/#/Array/to)


[take]: https://github.com/nodef/extra-ientries/wiki/take
[drop]: https://github.com/nodef/extra-ientries/wiki/drop
