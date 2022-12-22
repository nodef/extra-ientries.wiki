Find smallest and largest ientries.

> Similar: [range], [rangeEntries].<br>
> Similar: [min], [max], [range].

<br>

```javascript
function rangeEntries(x, fc, fm)
// x:  ientries
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", -3], ["d", -4]];
ientries.rangeEntries(x);
// → [ [ "d", -4 ], [ "b", 2 ] ]

ientries.rangeEntries(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ [ "a", 1 ], [ "d", -4 ] ]

ientries.rangeEntries(x, null, v => Math.abs(v));
// → [ [ "a", 1 ], [ "d", -4 ] ]
```

<br>
<br>


## References

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)


[min]: https://github.com/nodef/extra-ientries/wiki/min
[max]: https://github.com/nodef/extra-ientries/wiki/max
[range]: https://github.com/nodef/extra-ientries/wiki/range
[rangeEntries]: https://github.com/nodef/extra-ientries/wiki/rangeEntries
