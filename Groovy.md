[Groovy](http://groovy.codehaus.org/), introduced in 2003, is a dynamic language for the [JVM](http://en.wikipedia.org/wiki/Java_virtual_machine). It's a superset of [Java](https://github.com/gregorymorrison/euler1/wiki/java) with [Ruby](https://github.com/gregorymorrison/euler1/wiki/ruby)-like dynamic elements added. This gives a programmer the comfort of plain old Java while allowing them to adopt dynamic elements as they grow more comfortable. This version illustrates the traditional [imperative](http://en.wikipedia.org/wiki/Imperative_programming) [Euler1](http://projecteuler.net/problem=1) algorithm, with some dynamic declarations, and with the [OOP](http://en.wikipedia.org/wiki/Object-oriented_programming) omitted:

```groovy
// Euler1 in Groovy

BigInteger euler1 (Integer n) {
    retval = 0
    for (i=0; i<n; i++)
        if (i%3==0 || i%5==0)
            retval += i
    return retval
}

println "${ euler1(1000) }"
```

The traditional and dynamic subsets of Groovy functionality can be quite disjoint sets - a Java programmer would not even recognize anything in this next example:

```groovy
// Euler1 in Groovy

def euler1(n) { (0..n).findAll{x -> x%3==0 || x%5==0}.sum() }

print euler1(999) + '\n'
```

This dual nature of Groovy - that it can't decide if it is Java or Ruby - confounds me. The language has the feel of, well, Windows 8, with its dual interfaces written to support both servers and tablets. It has a design smell. Still, Groovy is actually quite fun, and this code took me no time at all to write. And it is very elegantly concise code.

Now let's try a [tail-recursive](http://paulbarry.com/articles/2009/08/30/tail-call-optimization) version:

```groovy
// DOES NOT WORK - JVM doesn't support tail recursion

def euler1
euler1 = { Integer n, BigInteger acc=1 ->
    if (n == 1) return acc

    if (n%3==0 || n%5==0)
        return euler1(n-1, acc+n)
    else
        return euler1(n-1, acc)
}

print euler1(999) + '\n'
```

D'Oh! Groovy, Y U No Work?

```bash
$ groovy euler1.grv
Caught: java.lang.StackOverflowError
 at euler1$_run_closure1.doCall(euler1.grv:11)
 at euler1$_run_closure1.doCall(euler1.grv:9) . . . 
```

Actually, it's not Groovy's fault - blame the JVM. [Stack Overflow](http://stackoverflow.com/) has this [explanation](http://stackoverflow.com/questions/105834/does-the-jvm-prevent-tail-call-optimizations)... I tried both proposed solutions on [this page](http://stackoverflow.com/questions/7374887/tail-recursion-with-groovy) but neither work with my version, 1.5, sigh...

Groovy comes with a console, so you can paste your code into the console and run it from there. Or, you can execute Groovy, passing your script in as an argument. Oh, and even with this trivial example, Groovy is as slow as an [asthmatic snail](http://www.odditycentral.com/wp-content/uploads/2010/04/giant-African-snail.jpg):

```bash
$ groovy euler1.grv
233168
```