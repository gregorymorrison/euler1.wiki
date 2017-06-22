Introduced in 1994, [Pike](http://pike.lysator.liu.se/) is a language in the [C](http://en.wikipedia.org/wiki/C_(programming_language))/[C++](http://en.wikipedia.org/wiki/C%2B%2B) family which was originally designed for the development of MUDs. It's interpreted, both statically and dynamically typed with strong typing, has garbage collection, and support for multiple language paradigms including [first-class functions](http://en.wikipedia.org/wiki/First-class_function) and [object-oriented programming](http://en.wikipedia.org/wiki/Object-oriented_programming).

Here's a standard iterative example of [Euler1](http://projecteuler.net/problem=1) in Pike, which looks very much like C:

```c
#!/usr/bin/pike
// Euler1 in Pike

int euler1 (int size) {
    int retval = 0;
    for (int i = 1; i < size; i++) {
        if (i % 3 == 0 || i % 5 == 0) {
            retval += i;
        }
    }
    return retval;
}

int main() {
    int euler = euler1(1000);
    write (euler + "\n");
    return 0;
}
```

Next is a functional version that uses [tail recursion](http://stackoverflow.com/questions/33923/what-is-tail-recursion) with an accumulator. One of the main points here is that the function _euler_ is [deterministic](http://en.wikipedia.org/wiki/Deterministic_algorithm) – it will always return the same output for a given input. This is accomplished in part by the absence of any variable manipulation – there are instead only functions which return values. The other main point is that this recursion uses tail call optimization – it’s written in such a way that an intelligent compiler can optimize its stack usage to be _[O(n) instead of O(n!)](http://en.wikipedia.org/wiki/Big_O_notation)_. In English, this means that your program will probably not crash even for hugely recursive calls.

```c
#!/usr/bin/pike
// Euler1 in Pike

int euler (int n, int acc) {
    if (n == 0) return acc;
    if (n % 3 == 0 || n % 5 == 0) {
        return euler (n-1, acc+n);
    } else {
        return euler (n-1, acc);
    }
}

int euler1 (int size) {
    return euler (size, 0);
}

int main() {
    write (euler1(999) + "\n");
    return 0;
}
```

Here’s another version using a [Quicksort](http://en.wikipedia.org/wiki/Quicksort)-based algorithm. Here we recursively break the list up in half and then reassemble it. Instead of sorting each half, though, we’ll filter the pivot value, converting it to 0 if it’s not divisible. Here, _euler()_ returns _euler()_ calculated on the half of the list before the pivot element, _euler()_ calculated on the half of the list after the pivot element, and the pivot element or 0, all added together. Pike doesn't seem to have a range generator function, so we've written our own. Also note here [array slicing](http://en.wikipedia.org/wiki/Array_slicing), which is welcome but verbose; Pike doesn't allow negative indices, unlike say [Python](http://www.python.org/).

```c
#!/usr/bin/pike
// Euler1 in Pike

array(int) myrange(int size) {
    array(int) ints = allocate(size);
    for (int i=0; i<size; i++) {
        ints[i] = i+1;
    }
    return ints;
}

int euler(array(int) ints) {
    if (sizeof(ints) == 0) return 0;

    int pivot = sizeof(ints) / 2;

    int pivotval = ints[pivot];
    if (pivotval % 3 > 0  &&  pivotval % 5 > 0)
        pivotval = 0;

    int pre = 0;
    if (0 < pivot)
        pre = euler( ints[0..pivot-1] );

    int post = 0;
    if (pivot+1 < sizeof(ints))
        post = euler( ints[pivot+1..sizeof(ints)-1] );

    return pre + pivotval + post;
}

int euler1 (int size) {
    return euler( myrange(size) );
}

int main () {
    write (euler1(999) + "\n");
    return 0;
}
```

Does Pike support [Functional programming](http://en.wikipedia.org/wiki/Functional_programming)? Well, it's built-in support is fairly weak; this is after all a language from the C family. It does support first-class functions and immutable objects using the _constant_ keyword. There are no built-in _map/filter/reduce_, though we can try to write our own. A real Functional style requires [immutability](http://en.wikipedia.org/wiki/Immutability), which we can accomplish through the use of [recursion](http://en.wikipedia.org/wiki/Recursion_(computer_science)). Notice that there is not a single assignment now, which guarantees that any multithreading will not step on each others' toes. And as you can see at the bottom with the calls made to _map/filter/reduce_, lambdas are defined as a code block surrounded by curly braces. Now, this might look like a lot of boilerplate, but the actual problem solution is now only a single elegant line (the italicized, bold line):

```c
#!/usr/bin/pike
// Euler1 in Pike

array(int) _myrange(int size, array(int) ints) {
    if (size > 0) {
        return _myrange(size-1, ({size})+ints);
    } else {
        return ints;
    }
}

array(int) myrange(int size) {
    return _myrange(size, ({}));
}

array(mixed) map (function f, array(mixed) objs) {
    if (sizeof(objs) == 1) {
        return ({ f(objs[0]) });
    } else {
        return ({ f(objs[0]) }) + objs[1..sizeof(objs)];
    }
}

array(mixed) filter (function f, array(mixed) objs) {
    if (f(objs[0])) {
        if (sizeof(objs) == 1) {
            return ({ objs[0] });
        } else {
            return ({ objs[0] }) + filter(f, objs[1..sizeof(objs)]);
        }
    } else if (sizeof(objs) == 1) {
        return ({});
    } else {
        return filter(f, objs[1..sizeof(objs)]);
    }
}

mixed reduce(function f, mixed acc, array(mixed) objs) {
    if (sizeof(objs) == 0) {
        return acc;
    } else if (sizeof(objs) == 1) {
        return reduce(f, f(acc, objs[0]), ({}));
    } else {
        return reduce(f, f(acc, objs[0]), objs[1..sizeof(objs)-1]);
    }
}

// now let's do our actual work //

int euler1(int size) {
    return reduce(lambda(int x, int y) {return x+y;}, 0,
        filter(lambda(int x) {return x%3==0 || x%5==0;},
            map(lambda(int x) {return x;}, 
                myrange(size))));
}

int main() {
    write( euler1(999) + "\n");
}
```

Another interesting characteristic of Pike is its use of types. They are mandatory, but you can specify a parameter to be a range of types. Above, we've declared _map/filter/reduce_ to take an array of type mixed, Pike's base generic type, which guarantees that our _map/filter/reduce_ are actually generic.

Here’s one more – an elegant algorithm based on an [observation](http://en.wikipedia.org/wiki/Time_complexity) by little Carl Friedrich Gauss. It operates in [O(1) constant time](http://en.wikipedia.org/wiki/Time_complexity). Don’t sweat it if this seems inscrutable; click the blog link above for an explanation.

```c
#!/usr/bin/pike
// Euler1 in Pike

int mysum (int n, int size) {
    return (pow((size/n),2) + (size/n)) * n / 2;
}

int euler1 (int size) {
    return mysum(3,size) + mysum(5,size) - mysum(15,size);
}

int main () {
    write (euler1(999) + "\n");
}
```

My experience with this language was okay. It's documentation is not excellent but adequate, though I found its C-style syntax and learning curve to be quite easy. I didn't find a useful debugger, though its error messages are very good. Pike can be installed on Debian by apt-get installing _pike_. Add a [shebang](http://en.wikipedia.org/wiki/Shebang_(Unix)) to your code and you can execute your Pike program directly from the command line:

```bash
$ euler1.pike
233168
$
```