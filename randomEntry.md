Pick an arbitrary entry.

> Similar: [randomEntry], [hasEntry].

<br>

```javascript
function randomEntry(x, fr)
// x:  ientries
// fr: random number generator ([0, 1))
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3]];
ientries.randomEntry(x);
// → [ "c", 3 ]

ientries.randomEntry(x);
// → [ "b", 2 ]
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)


[randomEntry]: https://github.com/nodef/extra-ientries/wiki/randomEntry
[hasEntry]: https://github.com/nodef/extra-ientries/wiki/hasEntry
