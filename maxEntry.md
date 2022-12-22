Find largest entry.

> Similar: [max], [maxEntry].<br>
> Similar: [min], [max], [range].

<br>

```javascript
function maxEntry(x, fc, fm)
// x:  ientries
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", -3], ["d", -4]];
ientries.maxEntry(x);
// → [ "b", 2 ]

ientries.maxEntry(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ "d", -4 ]

ientries.maxEntry(x, null, v => Math.abs(v));
// → [ "d", -4 ]
```

<br>
<br>


## References

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
- [Array.max: sugarjs](https://sugarjs.com/docs/#/Array/max)


[min]: https://github.com/nodef/extra-ientries/wiki/min
[max]: https://github.com/nodef/extra-ientries/wiki/max
[range]: https://github.com/nodef/extra-ientries/wiki/range
[maxEntry]: https://github.com/nodef/extra-ientries/wiki/maxEntry
