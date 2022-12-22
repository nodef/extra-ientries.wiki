Find first value passing a test (default order).

> Alternatives: [find], [findAll].<br>
> Similar: [find], [search], [searchValue].

<br>

```javascript
function find(x, ft)
// x:  ientries
// ft: test function (v, k, x)
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
ientries.find(x, v => v % 2 === 0);
// → 2                             ^

ientries.find(x, v => v % 8 === 0);
// → undefined
```

<br>
<br>


## References

- [Data.List.find: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:find)
- [List-Extra.find: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#find)
- [Array.find: sugarjs](https://sugarjs.com/docs/#/Array/find)


[find]: https://github.com/nodef/extra-ientries/wiki/find
[findAll]: https://github.com/nodef/extra-ientries/wiki/findAll
[search]: https://github.com/nodef/extra-ientries/wiki/search
[searchValue]: https://github.com/nodef/extra-ientries/wiki/searchValue
