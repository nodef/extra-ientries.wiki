Flatten nested ientries to given depth.

> Alternatives: [flat], [flatMap].

<br>

```javascript
function flat(x, n, fm, ft)
// x:  nested ientries
// n:  maximum depth [-1 ⇒ all]
// fm: map function (v, k, x)
// ft: test function for flatten (v, k, x) [is]
```

```javascript
const ientries = require('extra-ientries');

var x = [
  ["ab", [["a", 1], ["b", 2]]],
  ["cde", [["c", 3], ["de", [["d", 4], ["e", [["e", 5]]]]]]]
];
[...ientries.flat(x)];
// → [ [ "a", 1 ], [ "b", 2 ], [ "c", 3 ], [ "d", 4 ], [ "e", 5 ] ]

[...ientries.flat(x, 1)];
// → [ [ "a", 1 ], [ "b", 2 ], [ "c", 3 ], [ "de", [ [Array], [Array] ] ] ]

[...ientries.flat(x, 2)];
// → [
// →   [ "a", 1 ],
// →   [ "b", 2 ],
// →   [ "c", 3 ],
// →   [ "d", 4 ],
// →   [ "e", [ [Array] ] ]
// → ]
```

<br>
<br>


## References

- [Array.prototype.flat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flat)
- [_.flatten: lodash](https://lodash.com/docs/#flatten)
- [_.flattenDeep: lodash](https://lodash.com/docs/4.17.15#flattenDeep)
- [_.flattenDepth: lodash](https://lodash.com/docs/4.17.15#flattenDepth)
- [Array.flatten: sugarjs](https://sugarjs.com/docs/#/Array/flatten)


[flat]: https://github.com/nodef/extra-ientries/wiki/flat
[flatMap]: https://github.com/nodef/extra-ientries/wiki/flatMap
