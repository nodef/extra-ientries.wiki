Set value at key.

> Similar: [get], [set], [remove].

<br>

```javascript
function set(x, k, v)
// x: ientries
// k: key
// v: value
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 2], ["b", 4], ["c", 6], ["d", 8]];
[...ientries.set(x, "b", 40)];
// → [ [ "a", 2 ], [ "b", 40 ], [ "c", 6 ], [ "d", 8 ] ]

[...ientries.set(x, "d", 80)];
// → [ [ "a", 2 ], [ "b", 4 ], [ "c", 6 ], [ "d", 80 ] ]
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))


[set]: https://github.com/nodef/extra-ientries/wiki/set
[get]: https://github.com/nodef/extra-ientries/wiki/get
[remove]: https://github.com/nodef/extra-ientries/wiki/remove
