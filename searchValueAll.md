Finds keys with given value.

> Alternatives: [searchValue], [searchValueAll].<br>
> Similar: [search], [searchValue].

<br>

```javascript
function searchValueAll(x, v, fc, fm)
// x:  ientries
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", -2], ["c", 3], ["d", 2], ["e", 5]];
[...ientries.searchValueAll(x, 2)];
// → [ "d" ]                                ^

[...ientries.searchValueAll(x, 2, (a, b) => Math.abs(a) - Math.abs(b))];
// → [ "b", "d" ]      ^                    ^

[...ientries.searchValueAll(x, 2, null, v => Math.abs(v))];
// → [ "b", "d" ]      ^                    ^
```

<br>
<br>


## References

- [List-Extra.elemIndices: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndices)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)


[searchValue]: https://github.com/nodef/extra-ientries/wiki/searchValue
[searchValueAll]: https://github.com/nodef/extra-ientries/wiki/searchValueAll
[search]: https://github.com/nodef/extra-ientries/wiki/search
