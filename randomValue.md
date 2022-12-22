Pick an arbitrary value.

> Similar: [randomValue], [values], [hasValue].

<br>

```javascript
function randomValue(x, fr)
// x:  ientries
// fr: random number generator ([0, 1))
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3]];
ientries.randomValue(x);
// → 3

ientries.randomValue(x);
// → 2
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[randomValue]: https://github.com/nodef/extra-ientries/wiki/randomValue
[values]: https://github.com/nodef/extra-ientries/wiki/values
[hasValue]: https://github.com/nodef/extra-ientries/wiki/hasValue
