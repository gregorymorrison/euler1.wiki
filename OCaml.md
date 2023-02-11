[OCaml](http://caml.inria.fr/ocaml/) is an [object-oriented](http://en.wikipedia.org/wiki/Object-oriented_programming), statically typed, [functional](http://en.wikipedia.org/wiki/Functional_programming) language which debuted in 1996. Here is [Euler1](http://projecteuler.net/problem=1) in OCaml. This code is obviously of the formula-oriented variety like [Haskell](https://github.com/gregorymorrison/euler1/wiki/haskell). Note, for instance, that there are no mutable variables here - simply formulas for _range()_, _sum()_, _myTest()_, and _euler()_, which is a composition. Ocaml isn't strict about immutability - it just discourages it:

```ocaml
#!/usr/bin/ocaml
(* Euler1 in OCaml *)

let rec range i j = i :: if i>j then [] else (range (i+1) j);;
let sum xs = List.fold_left (+) 0 xs;;

let myTest = fun x -> if x mod 3 = 0 || x mod 5 = 0 then true else false;;

let euler n = sum (List.filter myTest (range 0 n));;

Printf.printf "%d\n" (euler 998);;
```

My version of Euler1 is probably not the most compact or idiomatic; I've only spent a few hours with this language. I imagine there are built-in facilities I could have used to shorten my code. Inspired no doubt by [Python](https://github.com/gregorymorrison/euler1/wiki/python), the OCaml community is making an effort to create a distribution with all kinds of bells and whistles - [Batteries Included](http://batteries.forge.ocamlcore.org/), which I'm sure would have shortened my code.

It took me ~3 or 4 hours to write this - not that bad. One thing that stumps me - why does _euler(998)_ work instead of _euler(999)_? Someone please solve this for me!

To get OCaml on Fedora, simply _yum install ocaml_. OCaml has a few ways to execute your code. Its compiler has an option to bundle an OCaml runtime with your code for distribution - nice! Here I simply execute my program as a script:

```bash
$ ./euler1.ocml
233168
```