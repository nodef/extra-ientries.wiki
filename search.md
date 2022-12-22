Finds key of an entry passing a test.

> Alternatives: [search], [searchAll].<br>
> Similar: [find], [search], [searchValue].

<br>

```javascript
function search(x, ft)
// x:  ientries
// ft: test function (v, k, x)
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 2]];
ientries.search(x, v => v === 2);
// → "b"                       ^

ientries.search(x, v => v === 4);
// → undefined
```

<br>
<br>


## References

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)


[search]: https://github.com/nodef/extra-ientries/wiki/search
[searchAll]: https://github.com/nodef/extra-ientries/wiki/searchAll
[find]: https://github.com/nodef/extra-ientries/wiki/find
[searchValue]: https://github.com/nodef/extra-ientries/wiki/searchValue
