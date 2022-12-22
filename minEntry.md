Find smallest entry.

> Similar: [min], [minEntry].<br>
> Similar: [min], [max], [range].

<br>

```javascript
function minEntry(x, fc, fm)
// x:  ientries
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", -3], ["d", -4]];
ientries.minEntry(x);
// → [ "d", -4 ]

ientries.minEntry(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ "a", 1 ]

ientries.minEntry(x, null, v => Math.abs(v));
// → [ "a", 1 ]
```

<br>
<br>


## References

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)
- [Array.min: sugarjs](https://sugarjs.com/docs/#/Array/min)


[min]: https://github.com/nodef/extra-ientries/wiki/min
[max]: https://github.com/nodef/extra-ientries/wiki/max
[range]: https://github.com/nodef/extra-ientries/wiki/range
[minEntry]: https://github.com/nodef/extra-ientries/wiki/minEntry
