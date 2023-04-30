(from Wikipedia) [Curry](https://curry.pages.ps.informatik.uni-kiel.de/curry-lang.org/) is an experimental [functional logic programming](https://en.wikipedia.org/wiki/Functional_logic_programming) language, based on the [Haskell](https://en.wikipedia.org/wiki/Haskell_(programming_language)) language. It merges elements of functional and logic programming, including [constraint programming](https://en.wikipedia.org/wiki/Constraint_programming) integration.

Here is a simple example of [Euler1](http://projecteuler.net/problem=1) using a list comprehension and a summation function:

```haskell
-- Euler1 in Curry

euler1 :: Int -> Int
euler1 n = foldr (+) 0 [x | x <- [0..n], x `mod` 3 == 0 || x `mod` 5 == 0]

main = putstrln (euler1 999)
```

Curry has full support for [functional](http://en.wikipedia.org/wiki/Functional_programming) operations. Here’s an example using the canonical functions map, filter, and fold. Map’s only purpose here obviously is for illustration, since it returns itself. It also demonstrates use of lambda - an anonymous inline function using the \ operator, and function composition, where we chain together our three functions with the $ operator:

```haskell
-- Euler1 in Curry

myMap    xs = map id xs
myFilter xs = filter (\ x -> x `mod` 3 == 0 || x `mod` 5 == 0) xs
myFold   xs = foldr (+) 0 xs

euler1 :: Int -> Int
euler1 n = myFold $ myFilter $ myMap [1 .. n]

main = print (euler1 (999))
```

Notice that we are not maintaining any state to solve our problem. No loops, no variables, no mutable state – only function application. We simply call map, filter, and fold, and get the solution. This is an important part of the solution of the concurrency problem – how do you keep threads from stepping on each other’s states? By eliminating mutable state!

Here’s a [functional](http://en.wikipedia.org/wiki/Functional_programming) version that uses [tail recursion](http://stackoverflow.com/questions/33923/what-is-tail-recursion) with an accumulator. One of the main points here is that the function _euler()_ is [deterministic](http://en.wikipedia.org/wiki/Deterministic_algorithm) – it will always return the same output for a given input. This is accomplished in part by the absence of any variable manipulation – there are instead only functions which return values. The other main point is that this recursion uses tail call optimization – it’s written in such a way that an intelligent compiler can optimize its stack usage to be _O(n)_ instead of _O(n!)_. In English, this means that your program will probably not crash even for hugely recursive calls.

```haskell
-- Euler1 in Curry

mod_3_5 :: Int -> Int
mod_3_5 n 
    | n `mod` 3 == 0 = n 
    | n `mod` 5 == 0 = n 
    | otherwise      = 0

euler1 :: Int -> Int
euler1 n = euler n 0
    where euler n acc
        | n == 0    = acc
        | otherwise = euler (n-1) (acc + mod_3_5 n)

main = print (euler1 999)
```

Here’s [one more](http://blog.smoothfriction.nl/archive/2011/01/23/powershell-fun-project-euler-1-gauss-being-smart.aspx) – an elegant algorithm based on an observation by little [Carl Friedrich Gauss](http://en.wikipedia.org/wiki/Carl_Friedrich_Gauss). It operates in [O(1) constant time](http://en.wikipedia.org/wiki/Time_complexity). Don’t sweat it if this seems inscrutable; click the blog link above for an explanation:

```haskell
-- Euler1 in Curry
import Float

mysum :: Int -> Int -> Int
mysum n size = (truncateFloat(floatFromInt(size `div` n)^2) + (size `div` n)) * n `div` 2 

euler1 :: Int -> Int
euler1 n = mysum 3 n + mysum 5 n - mysum 15 n

main = print (euler1 999)
```

[Münster Curry Compiler](http://danae.uni-muenster.de/curry/)

Curry also has an online interactive browser implementation that lets you kick the tires without any installation: http://www-ps.informatik.uni-kiel.de/~pakcs/webpakcs/main.cgi.

```bash
$ cyc -o euler1 euler1.curry
$ ./euler1
233168
$
```