Remove value at key.

> Similar: [get], [set], [remove].

<br>

```javascript
function remove(x, k)
// x: ientries
// k: key
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 2], ["b", 4], ["c", 6], ["d", 8]];
[...ientries.remove(x, "b")];
// → [ [ "a", 2 ], [ "c", 6 ], [ "d", 8 ] ]

[...ientries.remove(x, "d")];
// → [ [ "a", 2 ], [ "b", 4 ], [ "c", 6 ] ]
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))


[remove]: https://github.com/nodef/extra-ientries/wiki/remove
[get]: https://github.com/nodef/extra-ientries/wiki/get
[set]: https://github.com/nodef/extra-ientries/wiki/set
