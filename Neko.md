Neko

[Euler1](http://projecteuler.net/problem=1)

```javascript
// Euler1 in Neko

var euler1 = function(size) {
    result = 0;

    do {
        if size % 3 == 0 || size % 5 == 0
            result = result + size;
        size = size - 1;
    } while size > 0

    result;
}

$print(euler1(999) + "\n");
```

sdfg

```bash
$ nekoc euler1.neko
$ neko euler1.n
233168
$
```