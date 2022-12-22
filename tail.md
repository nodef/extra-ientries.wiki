Get values except first.

> Similar: [head], [tail].

<br>

```javascript
function tail(x)
// x: an iterable
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3]];
[...ientries.tail(x)];
// → [ [ "b", 2 ], [ "c", 3 ] ]

var x = [["a", 1]];
[...ientries.tail(x)];
// → []
```

<br>
<br>


## References

- [Data.List.tail: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)
- [_.tail: lodash](https://lodash.com/docs/4.17.15#tail)

[head]: https://github.com/nodef/extra-ientries/wiki/head
[tail]: https://github.com/nodef/extra-ientries/wiki/tail
