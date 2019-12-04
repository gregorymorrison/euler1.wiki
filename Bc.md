[bc](http://en.wikipedia.org/wiki/Bc_programming_language), introduced in 1975, is a calculator language for Unix. It's a simple [Procedural](http://en.wikipedia.org/wiki/Procedural_programming) language with syntax derived from [C](http://gdm9000.wordpress.com/2011/10/18/c/) that allows you to script complex calculations. It's designed as a desktop calculator, not as a general-purpose language, so it's missing a lot of functionality such as objects, first-class functions, pointers - originally it didn't even have any IO routines. It is a [Turing-Complete](http://en.wikipedia.org/wiki/Turing_completeness) language though - just one that you won't want to write anything too complex in. bc has been modernized over the years, with GNU adding a print statement for scripting, rudimentary exception handling, etc.

Here's a version of Euler1 in bc - surprise, it looks much like C. Note here the declaration of local variables using the _auto_ keyword:

```bash
#!/usr/bin/bc --quiet
/* Euler1 in bc */

define euler1(size) {
    auto i, retval
    retval = 0

    for (i = 1; i < size; i++) {
        if (i % 3 == 0 || i % 5 == 0) { retval += i }
    }
    return retval;
}

print "euler1 = ", euler1(1000), "\n"
quit
```

Here's a functional version that uses [tail recursion](http://stackoverflow.com/questions/33923/what-is-tail-recursion) with an accumulator. One of the main points here is that the function _euler()_ is [deterministic](http://en.wikipedia.org/wiki/Deterministic_algorithm) - it will always return the same output for a given input. This is accomplished in part by the absence of any variable manipulation - there are instead only functions which return values. The other main point is that this recursion uses tail call optimization - it's written in such a way that an intelligent compiler can optimize its stack usage to be _O(n)_ instead of _O(n!)_. In English, this means that your program will probably not crash even for hugely recursive calls.

```bash
#!/usr/bin/bc -q
/* Euler1 in bc */

define euler(n, acc) {
    if (n == 1) return acc;

    if (n % 3 == 0 || n % 5 == 0) {
        return euler(n-1, acc+n);
    } else {
        return euler(n-1, acc);
    }
}

define euler1(size) { return euler(size,0); }

print "euler1 = ", euler1(999), "\n"
quit
```

I tried to write a version of my Quicksort algorithm, but _bc_ makes this _very_ difficult, and I gave up. bc has an even worse idea of namespaces than [Awk](https://github.com/gdm9000/euler1/wiki/Awk). If you don't explicitly declare a variable as local, it is global; seriously? And even worse, a function maintains its local variable values upon subsequent calls - there is no way to reinitialize a function's variables (that I could find) once they have been initialized. WTF, bc?

bc has [associative arrays](https://en.wikipedia.org/wiki/Associative_array) like _bash_ and _awk_, which are basically just maps. But at least awk provides you some array functions like _length_ and _delete_. bc provides no array functions, so there's no good way I could find to clear out an array or find its length. I threw in the towel with Quicksort after a few hours. bc looks seriously gimped.

Likewise, bc has no first-class functions, though I'm not surprised. Its roots adhere closely to its _C_ heritage.

bc does run screamingly fast, so there is that. It does arbitrary-length math, which means you can have it do operations on numbers of unlimited length. And it does have math-based functions, such as being able to define the floating point precision you'd like. It's mainly a glorified calculator, surprise.

Here’s [one more](http://blog.smoothfriction.nl/archive/2011/01/23/powershell-fun-project-euler-1-gauss-being-smart.aspx) – an elegant algorithm based on an observation by little Carl Friedrich Gauss. It operates in [O(1) constant time](http://en.wikipedia.org/wiki/Time_complexity). Don’t sweat it if this seems inscrutable; click the blog link above for an explanation.

```bash
#!/usr/bin/bc -q
/* Euler1 in bc */

define my_sum(n, size) {
    return ((size/n)^2 + (size/n)) * n / 2;
}

define euler1(size) {
    return my_sum(3,size) + my_sum(5,size) - my_sum(15,size);
}

print "euler1 = ", euler1(999), "\n";
quit
```

Your Linux distro probably already has bc installed. Simply add a shebang to the top of your script and execute it:

```bash
$ ./euler1.bc
233168
$
```