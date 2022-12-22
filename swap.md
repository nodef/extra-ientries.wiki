Exchange two values.

<br>

```javascript
function swap(x, k, l)
// x: ientries
// k: a key
// l: another key
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
[...ientries.swap(x, "a", "b")];
// → [ [ "a", 2 ], [ "b", 1 ], [ "c", 3 ], [ "d", 4 ] ]

[...ientries.swap(x, "a", "d")];
// → [ [ "a", 4 ], [ "b", 2 ], [ "c", 3 ], [ "d", 1 ] ]
```

<br>
<br>


## References

- [List-Extra.swapAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#swapAt)
- [Collections.swap: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#swap(java.util.List,%20int,%20int))
- [pure-swap: @alferov](https://www.npmjs.com/package/pure-swap)
