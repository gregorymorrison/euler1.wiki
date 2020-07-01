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

```c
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
