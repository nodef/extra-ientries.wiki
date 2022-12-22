Discard ientries which pass a test.

> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

<br>

```javascript
function reject(x, ft)
// x:  ientries
// ft: test function (v, k, x)
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4], ["e", 5]];
[...ientries.reject(x, v => v % 2 === 1)];
// → [ [ "b", 2 ], [ "d", 4 ] ]

[...ientries.reject(x, v => v % 2 === 0)];
// → [ [ "a", 1 ], [ "c", 3 ], [ "e", 5 ] ]
```

<br>
<br>


## References

- [Data.List.filter: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:filter)
- [Array.prototype.filter: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [array_filter: PHP](https://www.php.net/manual/en/function.array-filter.php)
- [_.remove: lodash](https://lodash.com/docs/4.17.15#remove)
- [_.without: lodash](https://lodash.com/docs/4.17.15#without)
- [_.compact: lodash](https://lodash.com/docs/4.17.15#compact)
- [_.pull: lodash](https://lodash.com/docs/4.17.15#pull)
- [_.pullAll: lodash](https://lodash.com/docs/4.17.15#pullAll)
- [_.pullAllBy: lodash](https://lodash.com/docs/4.17.15#pullAllBy)
- [_.pullAllWith: lodash](https://lodash.com/docs/4.17.15#pullAllWith)
- [Array.filter: sugarjs](https://sugarjs.com/docs/#/Array/filter)
- [Array.exclude: sugarjs](https://sugarjs.com/docs/#/Array/exclude)
- [Array.compact: sugarjs](https://sugarjs.com/docs/#/Array/compact)
- [array-tools.where: @75lb](https://www.npmjs.com/package/array-tools)


[reject]: https://github.com/nodef/extra-ientries/wiki/reject
[map]: https://github.com/nodef/extra-ientries/wiki/map
[reduce]: https://github.com/nodef/extra-ientries/wiki/reduce
[filter]: https://github.com/nodef/extra-ientries/wiki/filter
[filterAt]: https://github.com/nodef/extra-ientries/wiki/filterAt
[rejectAt]: https://github.com/nodef/extra-ientries/wiki/rejectAt
