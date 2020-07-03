[D](http://www.digitalmars.com/d/2.0/index.html), introduced in 2001, is a modernized [C](http://gdm9000.wordpress.com/2011/10/18/c/). All of C's good parts were kept - programming-to-the-metal including inline assembly, compiling to native code, etc. Its bad parts were tossed out - memory management, [C++](http://en.wikipedia.org/wiki/C%2B%2B) complexity, etc. And many modern language developments were added - garbage collection, lambdas, concurrency support, etc. D supports multiple paradigms - imperative, OOP, functional, concurrent, and metaprogramming (whatever that last one is).

Since D is a superset of C, you can write plain-ass C code, which is just what I did for [Euler1](http://projecteuler.net/problem=1):

```d
// Euler1 in D

import std.stdio;

int euler1(int n) {
    int retval = 0;
    for (int i=1; i<n; i++) {
        if (i%3 == 0 || i%5 == 0) {
            retval += i;
        }
    }
    return retval;
}

int main(char[][] args)
{
    writeln( "Euler1 = ", euler1(1000) );
    return 0;
}
```

Here's a functional version that uses [tail recursion](http://stackoverflow.com/questions/33923/what-is-tail-recursion) with an accumulator. One of the main points here is that the function _euler()_ is [deterministic](http://en.wikipedia.org/wiki/Deterministic_algorithm) - it will always return the same output for a given input. This is accomplished in part by the absence of any variable manipulation - there are instead only functions which return values. The other main point is that this recursion uses tail call optimization - it's written in such a way that an intelligent compiler can optimize its stack usage to be [_O(n) instead of O(n!)_](http://en.wikipedia.org/wiki/Big_O_notation). In English, this means that your program will probably not crash even for hugely recursive calls.

```d
// Euler1 in D

import std.stdio;

int euler1(int n, int acc) {
    return n == 0 ? acc :
        euler1 (n-1, acc+(n%3==0 || n%5==0 ? n : 0) );
}

int main(char[][] args)
{
    writeln( "Euler1 = ", euler1(999, 0) );
    return 0;
}
```

Notice that we are not maintaining any state to solve our problem. No loops, no variables, no mutable state. We simply call _euler()_ recursively to get the solution. This is an important part of the solution of the concurrency problem - how do you keep threads from stepping on each other's states? By eliminating mutable state!

I wanted to try to write a version of my [Scheme](https://github.com/gdm9000/euler1/wiki/Scheme) program where I pass around an array of ints instead of _n_, peeling off the last one until the array is empty, but D is too low-level and requires assignments for managing memory, which I'll cover later. At any rate, here is my tail-recursion version, albeit with assignments:

```d
// Euler1 in D

import std.stdio;
import core.stdc.stdlib : free, malloc, realloc;

int* range(int start, int end) {
    int* ints = cast(int*) malloc(int.sizeof * (end-start));
    for (int i = start; i < end; i++) {
        ints[i-start] = i;
    }
    return ints;
}

int _euler(int n) {
    return n % 3 == 0 || n % 5 == 0 ? n : 0;
}

int euler(int* ints, int size, int acc) {
    if (size == 0) {
        return acc;
    }

    acc += _euler(ints[size-1]);
    ints = cast(int*) realloc(ints, int.sizeof*(size-1));
    return euler(ints, size-1, acc);
}

int euler1(int size) {
    int* ints = range(0, size);
    int sum = euler(ints, size, 0);
    free(ints);
    return sum;
}

int main() {
    writeln("Euler1 = ", euler1(1000));
    return 0;
}
```

Here's another version using a [Quicksort](http://en.wikipedia.org/wiki/Quicksort)-based algorithm. Here we recursively break the list up in half and then reassemble it. Instead of sorting each half, though, we’ll filter the pivot value, converting it to 0 if it’s not divisible. Here, _euler()_ returns _euler()_ calculated on the half of the list before the pivot element, _euler()_ calculated on the half of the list after the pivot element, and the pivot element or 0, all added together:

```d
// Euler1 in D

import std.stdio;
import core.stdc.stdlib;

int *slice(int start, int end) {
    int *ints = cast(int*)malloc(int.sizeof * (end-start));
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
    printf("Euler1 = %i\n", euler1(1000));
    return 0;
}
```

This took me a few hours to knock out; I had forgotten about how painful C's nonexistent memory management is. "Yay, pointers!" said nobody ever. C doesn't have array slicing, no surprise, so I had to roll my own. In my function slice, I declare memory from the heap for the array of ints I will construct using _malloc_. And you reference the array elements by an offset to this physical memory address. That's what the _int *_ syntax is - the memory address that I am passing around. When you're done with the memory, you tell C it can reclaim it using the _delete_ function. If you don't, you could quickly run out of memory from all these recursive calls. This is known as a _memory leak_. C really forces you to have a lower-level understanding of how the runtime works.

The other part that's awkward is that there is no array end. Since you just have a memory address, you have to keep track of how many elements you put in the array. You can ask C for 10 bytes of memory, and C is happy to let you actually use 20 - it will just return undefined garbage for the other 10. One trick people use is to put a special character, '\0', known as a _null terminator_, at the end of the memory requested to keep track of where it's supposed to end. This is a built-in convention with strings to let the runtime know when it can stop reading memory to console output, for example.

Here's a version in which I use the canonical functional _map/filter/reduce_. C doesn't have anything like this, so let's write some quick versions that take a function and an array, and return an array or an int. Of course C being C, we have to pass the array by reference as well as the array size. Now, filter returns a different size array than the one passed in, so we'll have to allocate memory for a new array, deallocate the original, and pass back the new array _and_ the new size. Since we're passing back two things, let's pass them both by reference - note _filter()'s_ _size_ is an int pointer, not an int.

Next, we'll define _myMap()_, _myFilter()_, and _myReduce()_ - the "lambdas" implemented as function pointers using C's ugly syntax. Finally, we allocate memory for our ints, call _map()_, _filter()_, and _reduce()_, then free our memory before printing the results. Map() here is used only for illustration; we are not interested in mapping anything in this problem, so _myMap()_ simply returns what was passed in. It's verbose and the syntax is ugly, but it is straightforward:

```d
// Euler1 in C

import std.stdio;
import core.stdc.stdlib;

int* range(int start, int end) {
 int *ints = cast(int*)malloc(int.sizeof * (end-start));
 for (int i = start; i < end; i++) {
  ints[i-start] = i;
 }
 return ints;
}

int* map(int function(int i) func, int* ints, int size) {
 for (int i = 0; i < size; i++) {
  ints[i] = func(ints[i]);
 }
 return ints;
}

int* filter(bool function(int i) func, int* ints, int* size) {
 int* newInts = cast(int*)malloc(int.sizeof * *size);
 int newSize = 0;
 for (int i = 0; i < *size; i++) {
  if (func(ints[i])) {
   newInts[newSize] = ints[i];
   newSize += 1;
  }
 }
 void* new_ptr = realloc(newInts, int.sizeof * newSize);
 free(ints);
 ints = newInts;
 *size = newSize;
 return ints;
}

int reduce(int function(int i, int j) func, int *ints, int size) {
 int result = 0;
 for (int i = 0; i < size; i++) {
  result = func(ints[i], result);
 }
 return result;
}


int myMap(int i) {
 return i;
}

bool myFilter(int i) {
 return i % 3 == 0 || i % 5 == 0;
}

int myReduce(int i, int j) {
 return i + j;
}


int euler1(int size) {
 int* ints = range(0, size);

 ints = map(&myMap, ints, size);
 ints = filter(&myFilter, ints, &size);
 int sum = reduce(&myReduce, ints, size);

 free(ints);
 return sum;
}

int main() {
 printf("euler1 = %i\n", euler1(1000));
 return 0;
}
```

I tried using the [LDC](http://www.dsource.org/projects/ldc) under Linux, but failed to get it to work. I did get the [GDC](http://dgcc.sourceforge.net/) compiler to work, easily, under [Cygwin](http://www.cygwin.com/), but Cygwin only supports D 1.x, not the more recent D 2.x.

I was very intrigued to explore D's additions of the functional and concurrent paradigms. Alas, these were added in D 2.x, so I didn't get to play with them. This language looks like it has a lot of potential, but my experience with D was that it still feels immature in its support, documentation, etc.

To run your code under GDC, simply compile to an executable, then, um, execute:

```bash
$ gdc euler.d -o euler1
$ ./euler1
Euler1 = 233168
$
```

I also tried to install the [DMD](https://www.digitalmars.com/) reference compiler in an Ubuntu container, but the apt-get version complained about obsolete dependencies, and apparently you can't install snap packages inside a container? Luckily, I found a D docker image, dlang2/dmd-ubuntu, which I was able to get working immediately. Well alright, we're in business!

```bash
$ docker run --rm -ti -v $(pwd):/src dlang2/dmd-ubuntu bash
$ cd /src
$ dmd euler1.d
$ ./euler1
Euler1 = 233168
$
```

Here’s [one more](http://blog.smoothfriction.nl/archive/2011/01/23/powershell-fun-project-euler-1-gauss-being-smart.aspx) – an elegant algorithm based on an observation by little [Carl Friedrich Gauss](http://en.wikipedia.org/wiki/Carl_Friedrich_Gauss). It operates in [O(1) constant time](http://en.wikipedia.org/wiki/Time_complexity). Don’t sweat it if this seems inscrutable; click the blog link above for an explanation:

```c
// Euler1 in D
import std.stdio;
import std.math;

double mySum(int n, int size) {
        float myFloor = floor(cast(float)(size/n));
        return (pow(myFloor, 2) + myFloor) * n / 2;
}

double euler1(int size) {
    return mySum(3, size) + mySum(5, size) - mySum(15, size);
}

int main() {
    writeln("Euler1 = ", euler1(999));
        return 0;
}
```
