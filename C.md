C is a general purpose programming language introduced in 1972. I grew up on C; my background is in procedural languages. And after not having looked at this language in years, it took me less than five minutes to get back in the saddle and bang out this version of [Euler1](http://projecteuler.net/problem=1). Verbose but elegant:

```c
// Euler1 in C
#include<stdio.h>

int euler(int n) {
    int retval = 0;
    for (int i=0; i<n; i++) {
        if ((i % 3 == 0) || (i % 5 == 0)) {
            retval += i;
        }
    }
    return retval;
}

main() {
    printf("%i\n", euler(1000));
}
```

My belated thanks to [Dennis Ritchie](http://en.wikipedia.org/wiki/Dennis_Ritchie) for giving us such a well-designed language.

To run this, I used the venerable [GCC](http://gcc.gnu.org/) compiler. Simply `apt-get install gcc`. Then compile to object code, enable execute permissions on the resultant object file, then execute:

```bash
$ g++ euler1 -o euler1
$ chmod +x euler1
$ ./euler1
euler1 = 233168
$
```
