C is a general purpose programming language introduced in 1972. I grew up on C; my background is in procedural languages. And after not having looked at this language in years, it took me less than five minutes to get back in the saddle and bang out this version of [Euler1](http://projecteuler.net/problem=1). Verbose but elegant:

```c
// Euler1 in C
#include<stdio.h>

int euler(int n) {
    int retval = 0;
    for (int i=0; i<n; i++) {
        if (i % 3 == 0 || i % 5 == 0) {
            retval += i;
        }
    }
    return retval;
}

main() {
    printf("%i\n", euler(1000));
}
```

Here's a functional version that uses [tail recursion](http://stackoverflow.com/questions/33923/what-is-tail-recursion) with an accumulator. One of the main points here is that the function _euler()_ is [deterministic](http://en.wikipedia.org/wiki/Deterministic_algorithm) - it will always return the same output for a given input. This is accomplished in part by the absence of any variable manipulation - there are instead only functions which return values. The other main point is that this recursion uses tail call optimization - it's written in such a way that an intelligent compiler can optimize its stack usage to be [_O(n) instead of O(n!)_](http://en.wikipedia.org/wiki/Big_O_notation). In English, this means that your program will probably not crash even for hugely recursive calls.

```c
// Euler1 in C

#include<stdio.h>

int euler(int n, int acc) {
    if (n == 1) {
        return acc;
    } else if (n % 3 == 0 || n % 5 == 0) {
        return euler(n-1, acc+n);
    } else {
        return euler(n-1, acc);
    }
}

main() {
    printf("euler1 = %i\n", euler(999, 0));
}
```

This is no surprise, but I am finding _gcc's_ compiler error output to be excellent - among the best I've used. This is due no doubt to the decades of maturity it enjoys.

Here's another version using a [Quicksort](http://en.wikipedia.org/wiki/Quicksort)-based algorithm. Here we recursively break the list up in half and then reassemble it. Instead of sorting each half, though, we’ll filter the pivot value, converting it to 0 if it’s not divisible. Here, _euler()_ returns _euler()_ calculated on the half of the list before the pivot element, _euler()_ calculated on the half of the list after the pivot element, and the pivot element or 0, all added together:

```c
// Euler1 in C

#include<stdio.h>
#include<stdlib.h>
#include<math.h>

int *slice(int start, int end) {
    int *ints = malloc(sizeof(int) * end-start);
    for (int i = start; i < end; i++) {
        ints[i-start] = i;
    }
    return ints;
}

int euler(int *ints, int size) {
    if (size == 0) {
        return 0;
    }

    int pivot = size / 2;
    int pivotVal = (ints[pivot]%3 == 0 || ints[pivot]%5 == 0) ? ints[pivot] : 0;

    int pre = 0;
    if (ints[pivot]-ints[0] > 0) {
        int *preInts = slice(ints[0], ints[pivot]);
        int preSize = ints[pivot] - ints[0];
        pre = euler(preInts, preSize);
        free(preInts);
    }

    int post = 0;
    if (ints[size-1] - ints[pivot] > 0) {
        int *postInts = slice(ints[pivot]+1, ints[size-1]+1);
        int postSize = (ints[size-1]+1) - (ints[pivot]+1);
        post = euler(postInts, postSize);
        free(postInts);
    }

    return pre + pivotVal + post;
}

int euler1(int size) {
    int *ints = slice(0, size);
    int sum = euler(ints, size);
    free(ints);
    return sum;
}

int main() {
    printf("euler1 = %i\n", euler1(1000));
    return 0;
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