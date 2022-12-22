Break ientries into chunks of given size.

<br>

```javascript
function chunk(x, n, s)
// x: ientries
// n: chunk size [1]
// s: chunk step [n]
```

```javascript
const ientries = require('extra-ientries');

var x = [
  ["a", 1], ["b", 2], ["c", 3], ["d", 4],
  ["e", 5], ["f", 6], ["g", 7], ["h", 8]
];
ientries.chunk(x, 3).map(x => [...x]);
// → [
// →   [ [ "a", 1 ], [ "b", 2 ], [ "c", 3 ] ],
// →   [ [ "d", 4 ], [ "e", 5 ], [ "f", 6 ] ],
// →   [ [ "g", 7 ], [ "h", 8 ] ]
// → ]

ientries.chunk(x, 2, 3).map(x => [...x]);
// → [
// →   [ [ "a", 1 ], [ "b", 2 ] ],
// →   [ [ "d", 4 ], [ "e", 5 ] ],
// →   [ [ "g", 7 ], [ "h", 8 ] ]
// → ]

ientries.chunk(x, 4, 3).map(x => [...x]);
// → [
// →   [ [ "a", 1 ], [ "b", 2 ], [ "c", 3 ], [ "d", 4 ] ],
// →   [ [ "d", 4 ], [ "e", 5 ], [ "f", 6 ], [ "g", 7 ] ],
// →   [ [ "g", 7 ], [ "h", 8 ] ]
// → ]
```

<br>
<br>


## References

- [List-Extra.groupsOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#groupsOf)
- [iterable_chunk: PHP](https://www.php.net/manual/en/function.iterable-chunk.php)
- [array_chunk: PHP](https://www.php.net/manual/en/function.array-chunk.php)
- [str_split: PHP](https://www.php.net/manual/en/function.str-split.php)
- [numpy.split: Python](https://docs.scipy.org/doc/numpy/reference/generated/numpy.split.html)
- [_.chunk: lodash](https://lodash.com/docs/4.17.15#chunk)
- [Array.inGroupsOf: sugarjs](https://sugarjs.com/docs/#/Array/inGroupsOf)
- [Array.inGroups: sugarjs](https://sugarjs.com/docs/#/Array/inGroups)
- [even-chunks: @addaleax](https://www.npmjs.com/package/even-chunks)
- [chunk: @ryancole](https://www.npmjs.com/package/chunk)
- [iterable.chunk: @zhiyelee](https://www.npmjs.com/package/iterable.chunk)
- [chunk-iterable: @haio](https://www.npmjs.com/package/chunk-iterable)
