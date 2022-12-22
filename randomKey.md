Pick an arbitrary key.

> Similar: [randomKey], [keys], [has].

<br>

```javascript
function randomKey(x, fr)
// x:  ientries
// fr: random number generator ([0, 1))
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3]];
ientries.randomKey(x);
// → "c"

ientries.randomKey(x);
// → "b"
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)


[randomKey]: https://github.com/nodef/extra-ientries/wiki/randomKey
[keys]: https://github.com/nodef/extra-ientries/wiki/keys
[has]: https://github.com/nodef/extra-ientries/wiki/has
