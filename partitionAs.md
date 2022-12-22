Segregate ientries by similarity.

> Alternatives: [partition], [partitionAs].

<br>

```javascript
function partitionAs(x, fm)
// x:  ientries
// fm: map function (v, k, x)
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
ientries.partitionAs(x, v => v % 2 == 0);
// → Map(2) {
// →   false => Map(2) { "a" => 1, "c" => 3 },
// →   true => Map(2) { "b" => 2, "d" => 4 }
// → }

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4], ["e", 5]];
ientries.partitionAs(x, v => v % 3);
// → Map(3) {
// →   1 => Map(2) { "a" => 1, "d" => 4 },
// →   2 => Map(2) { "b" => 2, "e" => 5 },
// →   0 => Map(1) { "c" => 3 }
// → }
```

<br>
<br>


## References

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)


[partition]: https://github.com/nodef/extra-ientries/wiki/partition
[partitionAs]: https://github.com/nodef/extra-ientries/wiki/partitionAs
