[Haskell](http://en.wikipedia.org/wiki/Haskell_(programming_language)), introduced in 1990, is the language that everyone says you should learn, because it will stretch your head. It's strictly [functional](http://en.wikipedia.org/wiki/Functional_programming), and everything is immutable. No, it's not named after [Eddie Haskell](http://en.wikipedia.org/wiki/Eddie_Haskell), smartass - it's named after logician [Haskell Curry](http://en.wikipedia.org/wiki/Haskell_Curry) (although when I invent my own language, I will be liberally sprinkling it with [LeaveItToBeaverisms](http://en.wikipedia.org/wiki/Leave_It_to_Beaver)).

Rigid adherence to ideology is frustrating. In [Java](http://www.oracle.com/technetwork/java/index.html), having to construe everything as an object is a pain in the ass. If I just want to perform a simple function, I have to define and instantiate a [functor](http://en.wikipedia.org/wiki/Function_object#In_Java) class. Likewise, Haskell insists on side-effect-free code - all code must be deterministic. For a given input to a function, the function must always return the same output.

So, performing any operation in Haskell that has side effects, like IO, is a pain in the ass. Haskell makes you play a little semantics game. It uses [monads](http://en.wikipedia.org/wiki/Monads_in_functional_programming), a complicated concept that can roughly be likened to encapsulation in [OOP](http://en.wikipedia.org/wiki/Object-oriented_programming). All impure operations with side effects are isolated to these special constructs, which lets you assert the purity of the rest of your code. It's a concept that doesn't exist outside of Functional languages because other languages don't have the purity hangup. Haskell has built-in monads for common impure operations like [IO](http://www.haskell.org/haskellwiki/Introduction_to_IO); you can also write your own. Don't get too worked up about it, though - just note its existence for now. Here is a simple example of [Euler1](http://projecteuler.net/problem=1) using a list comprehension and a summation function:

```haskell
-- Euler1 in Haskell

mySum [] = 0
mySum (x:xs) = x + mySum xs

euler1 (n) = mySum [x | x <- [0..n], x `mod` 3 == 0 || x `mod` 5 == 0]

main = do
    let result = euler1 999 
    putStrLn $ "euler1 = " ++ show result
```

Note the _(x:xs)_ syntax - this is borrowed from [Lisp](http://en.wikipedia.org/wiki/Lisp_(programming_language)) and [Standard ML](http://en.wikipedia.org/wiki/Standard_ML), and represents an array, where _x_ represents the first element and _xs_ represents the rest of the array.

Haskell does things that you've never seen in another language, like _pattern matching_. Mutiple methods with identical signatures, for example, are typically not allowed in other languages, but Haskell is quite happy with this. Haskell manages to resolve this discrepancy by defining a method with not just types, but actual values.

Here I've defined my own implementation of summation for illustration. The first two lines above define a function, _mySum()_, that takes one parameter, an array. When someone calls _mySum_ with an array containing something, the runtime starts at the top of the program and works its way down, looking for a method instance that takes an array with something. It sees that the first line defines an instance of _mySum_ that takes only an empty array and continues on. It then matches the method signature on the next line - the one with an array containing stuff. _mySum_ matching a non-empty array will return the first element of the array plus _mySum()_ called on the rest of the array. _mySum_ matching an empty array returns 0.

Here's a different version using the _IO.print_ monad. This one illustrates Haskell's optional strong typing. Haskell functions can return one value, so for a function signature with multiple values, all but the last are inputs. It uses the built-in right-fold function, and also generation of sequences from 0 to 999 counting by 3, 5, or 15. It subtracts the multiples of 15, since they're going the be the duplicate values found in the sequences of 3 and 5:

```haskell
-- Euler1 in Haskell

mysum :: Integer -> Integer -> Integer
mysum mul lim = foldr (+) 0 [0, mul .. lim-1]

euler1 :: Integer -> Integer
euler1 (n) = mysum 3 n + mysum 5 n - mysum 15 n

main :: IO ()
main = do
    let result = euler1 999 
    putStrLn $ "euler1 = " ++ show result
```

Here's a different version - I simply generate three arrays of ints up to 999, one step 3, one step 15 starting at 5, and one step 15 starting at 10. This covers all the ints divisible by 3 or 5 with no overlaps, and we simply sum them all up. Cool!

```haskell
-- Euler1 in Haskell

euler1 :: Integer -> Integer
euler1 a = sum $ [3,6..a] ++ [5,20..a] ++ [10,25..a]

main :: IO ()
main = do
    let result = euler1 999 
    putStrLn $ "euler1 = " ++ show result 
```

Here's a functional version that uses [tail recursion](http://stackoverflow.com/questions/33923/what-is-tail-recursion) with an accumulator. One of the main points here is that the function _euler()_ is [deterministic](http://en.wikipedia.org/wiki/Deterministic_algorithm) - it will always return the same output for a given input. This is accomplished in part by the absence of any variable manipulation - there are instead only functions which return values. The other main point is that this recursion uses tail call optimization - it's written in such a way that an intelligent compiler can optimize its stack usage to be [_O(n) instead of O(n!)_](http://en.wikipedia.org/wiki/Big_O_notation). In English, this means that your program will probably not crash even for hugely recursive calls. This version shows the use of [guards](https://www.futurelearn.com/courses/functional-programming-haskell/0/steps/27226) - Haskell's version of a case statement for predicate values. Haskell actually does also have a _case_ statement, though it is used for parameter-type pattern matching.

```haskell
-- Euler1 in Haskell

euler :: Integer -> Integer -> Integer
euler n acc
    | n == 0                           = acc
    | n `mod` 3 == 0 || n `mod` 5 == 0 = euler (n-1) (acc+n)
    | otherwise                        = euler (n-1) (acc)

euler1 :: Integer -> Integer
euler1 n = euler n 0 

main :: IO ()
main = do
    let result = euler1 999 
    putStrLn $ "euler1 = " ++ show result
```

Here's another version using a [Quicksort](http://en.wikipedia.org/wiki/Quicksort)-based algorithm. Here we recursively break the list up in half and then reassemble it. Instead of sorting each half, though, we’ll filter the pivot value, converting it to 0 if it’s not divisible. Here, _euler()_ returns _euler()_ calculated on the half of the list before the pivot element, _euler()_ calculated on the half of the list after the pivot element, and the pivot element or 0, all added together:

```haskell
-- Euler1 in Haskell

import Debug.Trace

debug = flip trace

slice :: [Int] -> Int -> Int -> [Int]
slice xs from to = do
    let result = drop from $ take to xs `debug` ("slice: " ++ show xs ++ ", " ++ show from ++ ", " ++ show to)
    result                              `debug` ("sliced: " ++ show result)

euler :: [Int] -> Int
euler xs =
    if length xs == 0
        then 0 `debug` ("returning 0")
        else do
            let pivot = (length xs) `div` 2
            let pre  = euler (slice xs 0 pivot)
            let post = euler (slice xs (pivot+1) (length xs))
            let pivotval = xs !! pivot
            if pivotval `mod` 3 == 0 || pivotval `mod` 5 == 0
                then pre + pivotval + post
                else pre + post

euler1 :: Int -> Int
euler1 n = euler [1..n]

main :: IO ()
main = do
    let result = euler1 999 
    putStrLn $ "euler1 = " ++ show result
```

Notice here that Haskell uses significant whitespace to define control flow. Haskell requires you to use indenting with spaces to define conditionals, loops, etc. This tripped me up quite a bit as my editor was set up to use tabs, and I kept getting mixed tabs and spaces. Make sure you fix your editor for spaces! Otherwise, Haskell will just spit out cryptic compiler messages like `euler1_6.hs:11:25: error: parse error on input 'let'`, and cause you to pull out clumps of hair in frustration.

This version took me most of a day to write. I got tripped up with Haskell's array functions. Arrays are 0-based, and I had to write my own _slice()_ function. Because of Haskell's insistence on no side effects, it doesn't play well with the standard _printf_-type debugging used in most languages. Still, it does need to provide some assistance, so I've left some debug output here as an example. Note, though, that Haskell will only print output once a function completes, so your print statements will probably be out of order. Also, print statements can't simply be dropped anywhere - they have to be related somehow to the return value. Note that my debug statements all either are at the return statement or where it is defined. WTF, Haskell? You really don't want to give anything away from your vaunted purity, I guess...

Haskell's implementation of Functional programming puts a big smile on my face. It's so straightforward and clean, it couldn't really be any simpler. [First-class functions](http://en.wikipedia.org/wiki/First-class_functions), lambdas, map, filter, reduce... [everything in its right place](http://www.youtube.com/watch?v=VrpGhEVyrk0):

```haskell
-- Euler1 in Haskell

myMap :: Int -> Int
myMap x = x

myFilter :: Int -> Bool
myFilter x = x `mod` 3 == 0 || x `mod` 5 == 0

myFold :: Int -> Int -> Int
myFold x y = x + y

euler1 :: Int -> Int
euler1 size = foldr myFold 0 (filter myFilter (map myMap [1..size]))

main :: IO ()
main = do
    let result = euler1 999
```

Let's rewrite the above using [point-free notation](https://stackoverflow.com/questions/944446/what-is-point-free-style-in-functional-programming). In point-free notation, function arguments are assumed so are not required. Note that _euler()_ combines _myMap()_, _myFilter()_, and _myFold()_ using [function composition](https://wiki.haskell.org/Function_composition). And also note that _myFilter()_ uses a [lambda](https://wiki.haskell.org/Anonymous_function) - an anonymous function. Fun fact: the use of the backslash before the x is supposed to represent the greek character lambda, λ.

```haskell
-- Euler1 in Haskell

myMap :: [Int] -> [Int]
myMap = map (\x -> x)

myFilter :: [Int] -> [Int]
myFilter = filter (\x -> x `mod` 3 == 0 || x `mod` 5 == 0)

myFold :: [Int] -> Int
myFold = sum

euler :: [Int] -> Int
euler = myFold . myFilter . myMap

euler1 :: Int -> Int
euler1 size = euler [1..size]

main :: IO ()
main = do
    let result = euler1 999 
    putStrLn $ "euler1 = " ++ show result
```

Here’s [one more](http://blog.smoothfriction.nl/archive/2011/01/23/powershell-fun-project-euler-1-gauss-being-smart.aspx) – an elegant algorithm based on an observation by little [Carl Friedrich Gauss](http://en.wikipedia.org/wiki/Carl_Friedrich_Gauss). It operates in [O(1) constant time](http://en.wikipedia.org/wiki/Time_complexity). Don’t sweat it if this seems inscrutable; click the blog link above for an explanation:

```haskell
-- Euler1 in Haskell

mysum :: Integer -> Integer -> Integer 
mysum mul lim = ((lim `div` mul)^2 + (lim `div` mul)) * mul `div` 2

euler1 :: Integer -> Integer
euler1 n = mysum 3 n + mysum 5 n - mysum 15 n

main :: IO ()
main = do
    let result = euler1 999 
    putStrLn $ "euler1 = " ++ show result
```

Despite the fact that I've read a lot about this language and thought that I would have no problem with it, I found that this exercise took me over a day to complete. The learning curve is steep, and the tools are not that forgiving. Still, this is undoubtedly a fun language. Give it a try. Plus, what's not to like about a language that's named after the coolest character in 'Leave It To Beaver'?

The instance of Haskell I'm using is the [Glasgow Haskell Compiler](http://www.haskell.org/ghc/) - `apt-get install ghc`. Haskell seems to run amazingly fast. To run this code, you need to compile your code and then execute the resultant object file:

```bash
$ ghc -o euler1_hs euler1.hs
$ chmod +x euler1_hs
$ ./euler1_hs
233168
```