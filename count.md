Count values which satisfy a test.

> Alternatives: [count], [countAs].

<br>

```javascript
function count(x, ft)
// x:  ientries
// ft: test function (v, k, x)
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 1], ["c", 2], ["d", 2], ["e", 4]];
ientries.count(x, v => v % 2 === 1);
// → 2

ientries.count(x, v => v % 2 === 0);
// → 3
```

<br>
<br>


## References

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [Array.count: sugarjs](https://sugarjs.com/docs/#/Array/count)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)


[count]: https://github.com/nodef/extra-ientries/wiki/count
[countAs]: https://github.com/nodef/extra-ientries/wiki/countAs
