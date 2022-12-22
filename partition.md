Segregate values by test result.

> Alternatives: [partition], [partitionAs].

<br>

```javascript
function partition(x, ft)
// x:  ientries
// ft: test function (v, k, x)
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
ientries.partition(x, v => v % 2 == 0).map(x => [...x]);
// → [ [ [ "b", 2 ], [ "d", 4 ] ], [ [ "a", 1 ], [ "c", 3 ] ] ]

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4], ["e", 5]];
ientries.partition(x, v => v % 2 == 1).map(x => [...x]);
// → [ [ [ "a", 1 ], [ "c", 3 ], [ "e", 5 ] ], [ [ "b", 2 ], [ "d", 4 ] ] ]
```

<br>
<br>


## References

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)


[partition]: https://github.com/nodef/extra-ientries/wiki/partition
[partitionAs]: https://github.com/nodef/extra-ientries/wiki/partitionAs
