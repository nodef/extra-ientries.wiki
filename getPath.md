Get value at path in nested ientries.

> Alternatives: [get], [getAll], [getPath], [hasPath].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
function getPath(x, p)
// x: nested ientries
// p: path
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 2], ["b", 4], ["c", 6]];
var y = [["x", x], ["e", 10], ["f", 12]];
ientries.getPath(y, ["e"]);
// → 10

ientries.getPath(y, ["x", "b"]);
// → 4

ientries.getPath(y, ["x", "b", "c"]);
// → undefined
```

<br>
<br>


## References

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)


[get]: https://github.com/nodef/extra-ientries/wiki/get
[getAll]: https://github.com/nodef/extra-ientries/wiki/getAll
[getPath]: https://github.com/nodef/extra-ientries/wiki/getPath
[hasPath]: https://github.com/nodef/extra-ientries/wiki/hasPath
[set]: https://github.com/nodef/extra-ientries/wiki/set
[remove]: https://github.com/nodef/extra-ientries/wiki/remove
