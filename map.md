Transform values of ientries.

> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

<br>

```javascript
function map(x, fm)
// x:  ientries
// fm: map function (v, k, x)
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
[...ientries.map(x, v => v * 2)];
// → [ [ "a", 2 ], [ "b", 4 ], [ "c", 6 ], [ "d", 8 ] ]
```

<br>
<br>


## References

- [Data.List.map: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:map)
- [Array.prototype.map: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
- [array_map: PHP](https://www.php.net/manual/en/function.array-map.php)
- [Array.map: sugarjs](https://sugarjs.com/docs/#/Array/map)
- [filter-collection: @dimd13](https://www.npmjs.com/package/filter-collection)


[map]: https://github.com/nodef/extra-ientries/wiki/map
[reduce]: https://github.com/nodef/extra-ientries/wiki/reduce
[filter]: https://github.com/nodef/extra-ientries/wiki/filter
[filterAt]: https://github.com/nodef/extra-ientries/wiki/filterAt
[reject]: https://github.com/nodef/extra-ientries/wiki/reject
[rejectAt]: https://github.com/nodef/extra-ientries/wiki/rejectAt
