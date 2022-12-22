Find the length of an iterable.

> Similar: [size], [isEmpty].

<br>

```javascript
function size(x, i?, I?)
// x: an iterable
// i: start index [0]
// I: end index [END]
```

```javascript
const ientries = require('extra-ientries');

var x = [["a", 1], ["b", 2], ["c", 3]];
ientries.size(x);
// → 3
```

<br>
<br>


## References

- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [Array.length: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/length)


[size]: https://github.com/nodef/extra-ientries/wiki/size
[isEmpty]: https://github.com/nodef/extra-ientries/wiki/isEmpty
