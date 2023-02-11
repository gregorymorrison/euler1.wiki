[Smalltalk](http://en.wikipedia.org/wiki/Smalltalk) is the first [Object-Oriented](http://en.wikipedia.org/wiki/Object-oriented_programming) language. Introduced in 1972, it was widely regarded at the time as a great language, but due to various circumstances time has passed it by. In Smalltalk, everything is an object, and every communication between objects is a message. Here is a version of [Euler1](http://projecteuler.net/problem=1) in which I extend the parent class _Integer_ to include a new method - a [Haskell](http://en.wikipedia.org/wiki/Haskell_(programming_language))-style algorithm. It has an range iterator with _self_ as its upper bound, and here the caret is a return operator:

```smalltalk
"Euler1 in Smalltalk"

Integer extend [
    Euler1 [
        ^ ((1 to: self)
            select: [:x | ((x \\ 3) = 0 or: [(x \\ 5) = 0])])
            fold: [ :x :y | x + y ]
    ]
]

(999 Euler1) displayNl
```

Since everything is an object, my algorithm has to inherit from some parent class. I chose class _Integer_, since the result will be an integer. It feels like an abuse of design, but it works fine. Any Smalltalkers out there know if this is good or bad design? Smalltalk's overall feel is pretty weird, though it's strict purity is attractive. The last line above has the method _Euler1_ being a message sent to class instance _999_. The integer's instantiation returns a value which is then sent as a message to the IO routine _displayNl_. Everything is chained together in this manner.

Since everything in Smalltalk is an object, even standalone functions must be construed as objects - called _blocks_. Here is Euler1 as a block which implements the brute-force solution of looping through numbers manually and checking each one. The default return value of a block is the value evaluated on the last line:

```smalltalk
"Euler1 in Smalltalk"

Euler1 := [ :size | 
    result := 0.

    0 to: size do: [:i |
        (i \\ 3 = 0 or: [i \\ 5 = 0])
        ifTrue: 
            [result := result + i].
    ].

    result.
].

(Euler1 value: 999) displayNl
```

Smalltalk has [Functional](http://onsmalltalk.com/on-simple-functional-idioms) programming constructs baked right in. Here are the canonical _collect/select/inject_; _collect_ does nothing and is included only for illustration. _Euler1_ is a [lambda](http://en.wikipedia.org/wiki/Lambda_(programming))- an anonymous function, though I happened to name it. One of the main points of Functional programming is that the program is [deterministic](http://en.wikipedia.org/wiki/Deterministic_algorithm) – it will always return the same output for a given input. This is illustrated in the block _Euler1_ by the absence of any variable manipulation – there are instead only methods which return values. As a matter of fact, it's simply one statement - a bunch of methods chained together using parentheses:

```smalltalk
"Euler1 in Smalltalk"

Euler1 := [ :size |
  (((1 to: size)
    collect: [:x | x])
      select: [:x | ((x \\ 3) = 0 or: [(x \\ 5) = 0])])
        inject: 0 into: [:x :y | x + y]
].

(Euler1 value: 999) displayNl
```

Here’s a functional version that uses [tail recursion](http://stackoverflow.com/questions/33923/what-is-tail-recursion) with an accumulator. Tail recursion is a technique that allows an intelligent compiler to optimize its stack usage to be _O(n)_ instead of _O(n!)_. In English, this means that your program will probably not crash even for hugely recursive calls. Note here how arguments are passed to functions. The function instance is passed the message _value_ with its value being the argument, and these are simply chained one after the other.

```smalltalk
"Euler1 in Smalltalk"

Euler := [ :n :acc |
    (n = 1)
    ifTrue:
        [acc]
    ifFalse: [
        (n \\ 3 = 0 or: [n \\ 5 = 0])
        ifTrue: 
            [Euler value: (n-1) value: (acc+n)]
        ifFalse: 
            [Euler value: (n-1) value: acc].
    ].
].

Euler1 := [ :n | Euler value: n value: 0 ].

(Euler1 value: 999) displayNl
```

Here’s another version using a [Quicksort](http://en.wikipedia.org/wiki/Quicksort)-based algorithm. Here we recursively break the list up in half and then reassemble it. Instead of sorting each half, though, we’ll filter the pivot value, converting it to _0_ if it’s not divisible. Here, _Euler()_ returns _Euler()_ calculated on the half of the list before the pivot element, _Euler()_ calculated on the half of the list after the pivot element, and the pivot element or 0, all added together. This code demonstrates Smalltalk's range generation and array slicing. Arrays in Smalltalk are 1-based. Be careful with this code - Smalltalk's stack frames seem to not be isolated the way I expected. Calling Euler recursively for _pre_ and _post_ here actually affects the value of local variables _pivotVal_ and _i_ following it. To address this, I simply moved their definitions _pre_ and _post_ instead of before. This seems like a bug in Smalltalk, but I'll assume it's ignorance on my part.

This example actually fails - it appears that Smalltalk cannot handle this much [recursion](https://en.wikipedia.org/wiki/Recursion), and simply hangs for size=1000. Even for size=100, Smalltalk returns the correct result, although it still produces a cryptic error message. :

```smalltalk
"Euler1 in Smalltalk"

Euler := [ :L |
    (L isEmpty)
    ifTrue:
        [ 0 ]
    ifFalse: [
        pivot := ((L size) // 2) max: 1.

        pre  := Euler value: (L copyFrom: 1 to: (pivot-1)).
        post := Euler value: (L copyFrom: (pivot+1) to: (L size)).

        pivotVal := L at: pivot.
        i := 0.
        (pivotVal \\ 3 = 0 or: [pivotVal \\ 5 = 0])
        ifTrue: 
            [i := pivotVal].

        i + pre + post.
    ].
].

Euler1 := [ :n | Euler value: (1 to: n) ].

(Euler1 value: 999) displayNl
```

Here's an elegant algorithm based on an [observation](http://blog.smoothfriction.nl/archive/2011/01/23/powershell-fun-project-euler-1-gauss-being-smart.aspx) by little Carl Friedrich Gauss. It operates in [O(1) constant time](http://en.wikipedia.org/wiki/Time_complexity). Don’t sweat it if this seems inscrutable; click the blog link above for an explanation.

```smalltalk
"Euler1 in Smalltalk"

mySum := [ :n :size | 
    (((size//n) raisedTo: 2) + (size//n)) * n // 2
].

Euler1 := [ :size |
    (mySum value:  3 value: size) +
    (mySum value:  5 value: size) -
    (mySum value: 15 value: size)
].

(Euler1 value: 999) displayNl
```

This language was a bit of a headscratcher for me. It took about an hour each to figure out how to do simple things such as print an integer or define a function. And it took me several hours just to figure out how to return a goddamn value from a function. The compiler messages are just okay, and the compiler is quite unforgiving about syntax. For example, version one above compiles fine with no periods following the closing square brackets, while version two does not. Expect a bit of a learning curve. One of the things Smalltalk is known for is being a complete programming environment. It's not _just_ an IDE - it's a complete windowing environment with its own text editor, GUI designer, etc. Normally if you want to write Smalltalk, you have to use its editor. Well, GNU has a version of Smalltalk - gnu-smalltalk, which lets you use Smalltalk's syntax and compiler on text files outside of an IDE. To run your code in [gnu-smalltalk](http://smalltalk.gnu.org/), simply invoke gst, passing it your code as an argument:

```bash
$ gst euler1.st
233168
$