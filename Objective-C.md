[Objective-C](http://en.wikipedia.org/wiki/Objective-C) is a superset of [C](https://github.com/gregorymorrison/euler1/wiki/c) introduced by Apple in 1983. On my first try with this language, I took my [Euler1.C](http://projecteuler.net/problem=1) program and tried compiling it with the GNU Objective-C compiler, [gcc-objc](http://gcc.gnu.org/).  Presto - it worked!

```c
// Euler1 in Objective-C
#import <stdio.h>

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

So what did we learn? Well, not much besides how to compile Objective C code. I still have not a clue what distinguishes this language. This language is yet another on my to-learn list.

To install Objective-C in [Fedora](http://fedoraproject.org/), install _gcc-objc_, _gnustep-base-devel_, and other assorted dependencies. Then compile and execute as follows. Warning - my _gcc-objc_ did compile my code, but not without setting some arcane compatibility mode option:

```bash
$ gcc -std=c99 euler1.m -o euler1
$ ./euler1
233168
```