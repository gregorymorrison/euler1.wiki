[Ceylon](http://ceylon-lang.org/) is a Java replacement introduced in 2011 by Red Hat and Gavin King, author of the ORM Hibernate. It's designed to It runs on both Java and JavaScript. It has static typing and strong typing.

Here’s a standard iterative example of [Euler1](http://projecteuler.net/problem=1) in Ceylon, which looks very much like Java. Note the keyword _variable_ - objects in Ceylon are immutable by defauelt unless declared _variable_:

```ceylon
// Euler1 in Ceylon

Integer euler1(Integer size) {
    variable Integer retval = 0;
    for (i in 1..size) {
        if (i%3 == 0 || i%5 == 0) {
                retval += i;
        }
    }
    return retval;
}

print ("``euler1(999)``");
```

One of Ceylon's fundamental data structures is the collection, which implements the [Iterable](http://modules.ceylon-lang.org/repo/1/ceylon/language/1.0.0/module-doc/Iterable.type.html) interface. This interface has a rich set of functions, including the [Functional](http://en.wikipedia.org/wiki/Functional_programming) [map/filter/fold](http://jwb.io/20121224-understanding-map-filter-and-fold.html). These functions are built right into the language - nice! Ceylon also has built-in support for other Functional programming features, such as [immutability](http://campus.miles.no/2013/05/02/why-care-about-functional-programming-part-1-immutability/) (see _variable_ above), [first-class functions](http://en.wikipedia.org/wiki/First-class_function), [anonymous functions](http://en.wikipedia.org/wiki/Anonymous_function) (note the arguments passed to map and filter), and [currying](http://en.wikipedia.org/wiki/Currying). Here's Euler1 implemented with map/filter/fold:

```ceylon
// Euler1 in Ceylon

Integer euler1(Integer size) {
    Iterable<Integer> ints = (1..size);
    return ints
        .map((Integer i) => i)
        .filter((Integer i) => i%3==0 || i%5==0);
        .fold(0, plus<Integer>);
}

print ("``euler1(999)``");
```

I must admit that I had significant frustration with Ceylon's type system in the above example. Ceylon is very strict, and it took me a few hours to figure out what types I needed to declare to make the runtime happy.

Ceylon has [comprehensions](http://en.wikipedia.org/wiki/List_comprehension) - syntactic sugar for the imperative for-loop/if-then, or the functional map/filter. Very nice!

```ceylon
// Euler1 in Ceylon

Integer euler1(Integer size) {

```ceylon
// Euler1 in Ceylon

Integer euler1(Integer size) {
    return [for (i in 1..size) if (i%3==0 || i%5==0) i].fold(0, plus<Integer>);
}

print ("``euler1(999)``");
```

Next is a functional version that uses [tail recursion](http://stackoverflow.com/questions/33923/what-is-tail-recursion) with an accumulator. One of the main points here is that the function _euler_ is [deterministic](http://en.wikipedia.org/wiki/Deterministic_algorithm) – it will always return the same output for a given input. This is accomplished in part by the absence of any variable manipulation – there are instead only functions which return values. The other main point is that this recursion uses tail call optimization – it’s written in such a way that an intelligent compiler can optimize its stack usage to be [O(n) instead of O(n!)](http://en.wikipedia.org/wiki/Big_O_notation). In English, this means that your program will probably not crash even for hugely recursive calls. Here we pass around a list of integers, and peel off the first one each iteration. Note here the use of  Iterable's methods _first_, _rest_ and _nonempty_:

```ceylon
// Euler1 in Ceylon

Integer euler(Integer[] ints, Integer acc) {
    if (nonempty ints) {
        Integer n = ints.first%3 == 0 || ints.first%5 == 0 then ints.first else 0;
        return euler(ints.rest, acc+n);
    } else {
        return acc;
    }
}

Integer euler1(Integer size) {
    return euler(1..size, 0);
}

print ("``euler1(999)``");
```

Here’s another version using a [Quicksort](http://en.wikipedia.org/wiki/Quicksort)-based algorithm. Here we recursively break the list up in half and then reassemble it. Instead of sorting each half, though, we’ll filter the pivot value, converting it to 0 if it’s not divisible. Here, _euler()_ returns _euler()_ calculated on the half of the list before the pivot element, _euler()_ calculated on the half of the list after the pivot element, and the pivot element or 0, all added together.

```ceylon
// Euler1 in Ceylon

Integer euler(Integer[] ints) {
    if (ints.empty) { return 0; }

    Integer pivot = ints.size / 2;

    Integer pivotval;
    Integer? _pivotval = ints[pivot];
    if (exists _pivotval) {
        if (_pivotval%3 == 0 || _pivotval%5==0) {
            pivotval = _pivotval;
        } else {
            pivotval = 0;
        }
    } else {
        pivotval = 0;
    }

    Integer pre;
    if (0 < pivot) {
        pre = euler( ints[0..pivot-1] );
    } else {
        pre = 0;
    }

    Integer post;
    if (pivot+1 < ints.size) {
        post = euler( ints[pivot+1..ints.size-1] );
    } else {
        post = 0;
    }

    return pre + pivotval + post;
}

Integer euler1 (Integer size) {
    return euler(1..size);
}

print ("``euler1(999)``");
```

Here’s [one more](http://blog.smoothfriction.nl/archive/2011/01/23/powershell-fun-project-euler-1-gauss-being-smart.aspx) – an elegant algorithm based on an observation by little Carl Friedrich Gauss. It operates in [O(1)](http://en.wikipedia.org/wiki/Time_complexity) constant time. Don’t sweat it if this seems inscrutable; click the blog link above for an explanation.

```ceylon
// Euler1 in Ceylon

Integer mysum (Integer n, Integer size) {
    return ((size/n)^2 + size/n) * n / 2;
}

Integer euler1(Integer size) {
        return mysum(3,size) + mysum(5,size) - mysum(15,size);
}

print ("``euler1(999)``");
```

Overall, Ceylon feels like a very well-designed language, with excellent documentation. If you'd like to try it out, they have an online editor/interpreter available at http://try.ceylon-lang.org/.
