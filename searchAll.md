Find keys of ientries passing a test.

> Alternatives: [search], [searchAll].<br>
> Similar: [search], [searchValue].

<br>

```javascript
function searchAll(x, ft)
// x:  ientries
// ft: test function (v, k, x)
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3], ["d", -2]];
[...ientries.searchAll(x, v => v === 2)];
// → [ "b" ]           ^

[...ientries.searchAll(x, v => Math.abs(v) === 2)];
// → [ "b", "d" ]      ^                   ^
```

<br>
<br>


## References

- [List-Extra.elemIndices: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndices)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)


[search]: https://github.com/nodef/extra-ientries/wiki/search
[searchAll]: https://github.com/nodef/extra-ientries/wiki/searchAll
[searchValue]: https://github.com/nodef/extra-ientries/wiki/searchValue
