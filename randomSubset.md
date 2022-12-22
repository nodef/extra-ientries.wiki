Pick an arbitrary subset.

> Similar: [randomSubset], [subsets], [hasSubset].

<br>

```javascript
function randomSubset(x, n, fr)
// x:  ientries
// n:  number of ientries [-1 ⇒ any]
// fr: random number generator ([0, 1))
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
[...ientries.randomSubset(x)];
// → [ [ "a", 1 ], [ "d", 4 ] ]

[...ientries.randomSubset(x, 3)];
// → [ [ "a", 1 ], [ "b", 2 ], [ "d", 4 ] ]

[...ientries.randomSubset(x, 2)];
// → [ [ "b", 2 ], [ "d", 4 ] ]
```

<br>
<br>


## References

- [shuffle: PHP](https://www.php.net/manual/en/function.shuffle.php)
- [shuffle-seed: @webcaetano](https://www.npmjs.com/package/shuffle-seed)
- [shuffle-array: @pazguille](https://www.npmjs.com/package/shuffle-array)
- [Seeding the random number generator in Javascript](https://stackoverflow.com/a/47593316/1413259)


[randomSubset]: https://github.com/nodef/extra-ientries/wiki/randomSubset
[subsets]: https://github.com/nodef/extra-ientries/wiki/subsets
[hasSubset]: https://github.com/nodef/extra-ientries/wiki/hasSubset
