[Scala](http://www.scala-lang.org/), introduced in 2003, is an [object-oriented](http://en.wikipedia.org/wiki/Object-oriented_programming), [functional](http://en.wikipedia.org/wiki/Functional_programming) language for the [JVM](http://en.wikipedia.org/wiki/Java_virtual_machine). Scala looks like it will be useful and fun to learn, but it seems to have a steep learning curve for me. It took me a whole day to figure out the constructs for even this simple version of [Euler1](http://projecteuler.net/problem=1):

```scala
// Euler1 in Scala

object euler1 {
    def calc(x: Int): Int = {
        val ints = (1 to x).filter(i => i%3==0 || i%5==0)
        return ints.foldLeft(0) { (total,n) => total+n }
    }

    def main(args: Array[String]) = {
        Console.println( calc(999) )
    }
}
```

To install Scala on Fedora, simply _yum install scala_. Scala programs are executed like Java. First compile using the compiler, then run using the runtime:

```bash
$ scalac euler1.scl
$ scala -cp . euler1
233168
$
```