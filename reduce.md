Reduce values of ientries to a single value.

> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

<br>

```javascript
function reduce(x, fr, acc?)
// x:   ientries
// fr:  reduce function (acc, v, k, x)
// acc: initial value
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
ientries.reduce(x, (acc, v) => acc+v);
// → 10

ientries.reduce(x, (acc, v) => acc+v, 100);
// → 110
```

<br>
<br>


## References

- [Data.List.reduce: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:reduce)
- [Array.prototype.reduce: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
- [iterable_reduce: PHP](https://www.php.net/manual/en/function.iterable-reduce.php)
- [Array.reduce: sugarjs](https://sugarjs.com/docs/#/ES5/Array/reduce)


[map]: https://github.com/nodef/extra-ientries/wiki/map
[reduce]: https://github.com/nodef/extra-ientries/wiki/reduce
[filter]: https://github.com/nodef/extra-ientries/wiki/filter
[filterAt]: https://github.com/nodef/extra-ientries/wiki/filterAt
[reject]: https://github.com/nodef/extra-ientries/wiki/reject
[rejectAt]: https://github.com/nodef/extra-ientries/wiki/rejectAt
