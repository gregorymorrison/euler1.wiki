[Clojure](http://clojure.org/), introduced in 2007, is an interesting beast – a [Lisp](https://github.com/gdm9000/euler1/wiki/Lisp) for the [JVM](http://en.wikipedia.org/wiki/Java_virtual_machine). Not only will you be able to sneak a Lisp into your workplace, but it is a first-class citizen, able to utilize all your existing [Java](https://github.com/gdm9000/euler1/wiki/Java) libraries. Clojure is distributed simply as a jar file that you add to your JVM. Give it a try!

Here is [Euler1](http://projecteuler.net/problem=1) in Clojure. It uses a [list comprehension](http://en.wikipedia.org/wiki/List_comprehension#Clojure) and _reduce_. It looks even simpler than my first Lisp example; Clojure has a _range_ function built in, for example:

```clojure
; Euler1 in Clojure

(defn euler1 [x]
    (reduce +
        (for [n (range x) :when (or (= (mod n 3) 0) (= (mod n 5) 0))]
            n)))

(pr (euler1 1000))
```

Here is another version, which took me an hour to write. It’s analogous to my [Standard ML](https://github.com/gdm9000/euler1/wiki/standard-ml) version, which uses [tail recursion](http://paulbarry.com/articles/2009/08/30/tail-call-optimization) and an accumulator. Notice also the multiple method signatures for _euler1()_ – the first one takes one param while the second takes two. This lets us internally initialize an accumulator for our recursion:

```clojure
; Euler1 in Clojure

(defn euler1
    ([n] (euler1 n 0))
    ([n acc] (if (= n 0)
        acc
        (if (or (=(mod n 3)0) (=(mod n 5)0))
            (recur (- n 1) (+ acc n))
            (recur (- n 1) acc)))))

(pr (euler1 999))
```

Here’s a rewrite of my third Lisp example, in which I recursively pass around a list instead of an integer. It’s very similar to the Lisp version:

```clojure
; Euler1 in Clojure

(defn mod-3-5 [n]
    (if (or (=(mod n 3)0) (=(mod n 5)0))  n  0))

(defn euler [lst acc]
    (if (not-empty lst)
        (recur (rest lst) (+ acc (mod-3-5 (first lst))))
        acc))

(defn euler1 [n]
    (euler (range n) 0))

(pr (euler1 1000))
```

Let’s write a [Quicksort](http://en.wikipedia.org/wiki/Quicksort) variant – break the list up into halves and a middle element, call _euler1()_ recursively on both halves, and return a value for the middle element plus the return value of both halves. I couldn’t find an [array slicing](http://en.wikipedia.org/wiki/Array_slicing) function, so let’s also roll our own. This version also shows the use of local variables with the _let_ statement:

```clojure
; Euler1 in Clojure

(defn slice [coll a b]
    ; a - 1-based starting index
    ; b - inclusive ending index
    (let [[x y] (split-at (dec a) coll)]
        (take (inc (- b a)) y)))

(defn mod-3-5 [n]
    (if (or (=(mod n 3)0) (=(mod n 5)0))  n  0))

(defn euler1 [coll]
    (if (empty? coll)
        0
        ; find the midpoint of the list
        (let [pivot (quot (count coll) 2)]
            ; return a value for the middle element
            (+ (mod-3-5 (nth coll pivot))
                ; plus the calculated value of the first half of the list
                (euler1 (slice coll 1 pivot))
                ; plus the calculated value of the last half of the list
                (euler1 (slice coll (+ pivot 2)(count coll)))))))

(println (euler1 (range 1000)))
```

Here’s a version in which I define my own _map/filter/reduce_ functions, and then simply apply them. _Map_’s only purpose here is for illustration, since it returns itself. _Map_ and _filter_ demonstrates use of a [lambda](http://en.wikipedia.org/wiki/Anonymous_function) – an anonymous function. Note that there is no [recursion](https://en.wikipedia.org/wiki/Recursion) or looping involved:

```clojure
; Euler1 in Clojure

(defn myMap [lst]
    (map (fn [x] x) lst))

(defn myFilter [lst]
    (filter
        #(or (= (mod % 3) 0) (= (mod % 5) 0))
        lst))

(defn myReduce [lst]
    (reduce + lst))

(defn euler1 [lst]
    (myReduce (myFilter (myMap lst))))

(pr (euler1 (range 1000)))
```

Functions in Clojure are [first-class](http://en.wikipedia.org/wiki/First-class_function), meaning they are as easy to manipulate as data. Let’s build off the previous example, but this time we’ll store our _map/filter/reduce_ functions in a list. We’ll pass the functions and the integers into _euler1(), and recursively apply the first function to the integers until the function list is empty:

```clojure
; Euler1 in Clojure

(defn myMap [lst]
    (map (fn [x] x) lst))

(defn myFilter [lst]
    (filter
        #(or (= (mod % 3) 0) (= (mod % 5) 0))
        lst))

(defn myReduce [lst]
    (reduce + lst))

(defn euler1 [fns data]
    (if (not-empty fns)
        (recur (rest fns) ((first fns) data))
        data))

(pr (euler1 [myMap myFilter myReduce] (range 1000)))
```

Here’s [one more](http://blog.smoothfriction.nl/archive/2011/01/23/powershell-fun-project-euler-1-gauss-being-smart.aspx) – an elegant algorithm based on an observation by little Carl Friedrich Gauss. It operates in [O(1) constant time](http://en.wikipedia.org/wiki/Time_complexity). Don’t sweat it if this seems inscrutable; click the blog link above for an explanation. I couldn’t find an exponent function, so I rolled my own. Also, Lisps seem to suck at making long math expressions legible, so I’ve attempted to clarify it with indentation:

```clojure
; Euler1 in Clojure

(defn expt
    ([n x] 
        (expt n x 1))
    ([n x acc]
        (if (= 0 x)
            acc
            (expt n (- x 1) (* n acc)))))

(defn mySum [n size]
  (* n 
    (int 
      (/
        (+ 
          (expt (int (/ size n)) 2) 
          (int (/ size n)))
        2))))

(defn euler1 [size]
  (- (+ (mySum 3 size) (mySum 5 size)) (mySum 15 size)))

(pr (euler1 999))
```

One of Lisp’s greatest claims to fame is its regular syntax. It may appear illegible at first, but Lisp is not designed for _human-readability_ – it’s designed for _machine-readability_. Unlike other languages where your code is written as a bunch of text, Lisp is written as collection of syntax symbols having a regular grammar. Lisp also has a precompilation stage called [macros](http://www.apl.jhu.edu/~hall/Lisp-Notes/Macros.html) which generate and substitute code using user-defined routines, allowing you to extend the language arbitrarily. What does all this mean? Since I’m a macro novice myself, I’ll borrow some material from [this StackOverflow answer](http://stackoverflow.com/a/4621882/105101). Let’s say you’re fond of the Python lisp comprehension syntax:

```python
    S = [x for x in range(1000) if x%3==0 or x%5==0]
```

Well, Clojure doesn’t have anything like that, but don’t despair – Clojure lets you roll your own! The macro stage takes source tokens as input, transforms it, and then returns syntax that replaces the original tokens. I’ve attempted to use emojis to show how the the function parameters map to the arguments passed in for ease of illustration. Notice we do nothing with the tokens _in_ and _conditional_ – they exist merely as part of our list comprehension’s grammar:

```clojure
; Euler1 in Clojure

(defmacro lcomp [⚡️expression⚡️ 🍰for🍰 🌵var🌵 🅰️in🅰️ 🗡list🗡 🌍conditional🌍 🇬🇦conditional-test🇬🇦]
    `(🍰for🍰 [~🌵var🌵 ~🗡list🗡 :when ~🇬🇦conditional-test🇬🇦] ~⚡️expression⚡️))

(defn mod-3-5 [n]
    (or (=(mod n 3)0) (=(mod n 5)0)))

(prn (reduce + (lcomp ⚡️x⚡️ 🍰for🍰 🌵x🌵 🅰️in🅰️ 🗡(range 1000)🗡 🌍if🌍 🇬🇦(mod-3-5 x)🇬🇦)))
```

The following code is what is generated in my environment, returned by the macro and substituted for the original tokens:

```clojure
    (clojure.core/for [x (range 1000) :when (mod-3-5 x)] x)
```

Life with Clojure isn’t all roses. It took me most of a day to write the first simple example. This is due to the fact that Clojure just feels ‘beta’. Runtime error messages are good – they’re JVM stack traces. But compile-time error messages are rather cryptic and take some getting used to.

To run a Clojure program under Linux, simply add clojure.jar to your classpath, then execute clojure.jar, passing it your program as an argument:

```bash
$ export CLASSPATH=/usr/share/java/clojure.jar
$ java clojure.main euler1.clj
233168
```

For those following along with [cygwin](http://www.cygwin.com/), be careful. Java doesn’t understand cygwin paths – they’ll need to be converted first:

```bash
$ java -jar `cygpath -m /usr/share/java/clojure.jar` euler1.clj
233168
```

Clojure sports a spiffy [REPL](http://en.wikipedia.org/wiki/REPL) which I was able to get to work with Windows but not with cygwin.