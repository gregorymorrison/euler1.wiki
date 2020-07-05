[F#](http://msdn.microsoft.com/en-us/vstudio/hh388569.aspx), introduced in 2005, is Microsoft's version of [OCaml](http://gdm9000.wordpress.com/2011/10/15/ocaml/) for [.NET](http://msdn.microsoft.com/en-us/netframework). Which means that it's a [functional](http://msdn.microsoft.com/en-us/netframework) language that supports [OOP](http://en.wikipedia.org/wiki/Object-oriented_programming) and the .NET framework, among other things. So, without learning anything about F#, let's see how compatible F# is with OCaml. Let's see if it can execute this OCaml version of [Euler1](http://projecteuler.net/problem=1) a commenter sent me:

```ocaml
(* Euler1 in F# *)

let euler x =
    let rec aux i n =
        if i = 0 then n else
            aux (i-1)  (if i % 3 = 0 || i % 5 = 0 then n + i else n)
    in aux x 0

printfn "%i" (euler 999)
```

Well, the F# team has a handy-dandy [web client](http://www.tryfsharp.org/Tutorials.aspx#) that will let you try F# without installing anything - let's try that. Crossing my fingers, I pasted my code into the window and clicked _Run_. Wouldn't you know it - it worked! I got the following output:

```ocaml
233168
val euler : int -> int
```

That was too easy! How about the OCaml version that I wrote - the one based on my [Haskell](https://github.com/gregorymorrison/euler1/wiki/haskell) code with the weird 998 iterator size? Can anyone _please_ tell me why this version needs to operate on 998?

```ocaml
(* Euler1 in F# *)

let rec range i j = i :: if i>j then [] else (range (i+1) j);;
let sum xs = List.fold (+) 0 xs;;

let myTest = fun x -> if x % 3 = 0 || x % 5 = 0 then true else false;;

let euler n = sum (List.filter myTest (range 0 n));;

Printf.printf "%d\n" (euler 998);;
```

Well, at first it threw errors, but after changing the names of the fold and mod functions, it worked! It produces a lot of gibberish along with the solution:

```ocaml
val range : int -> int -> int list
>
val sum : int list -> int
>
val myTest : int -> bool
>
val euler : int -> int
> 233168
val it : unit = ()
> >
```

So it appears that F# really is OCaml on .NET.

To set up a compiler, I tried [these instructions](https://www.digitalocean.com/community/tutorials/how-to-install-f-and-set-up-a-local-programming-environment-on-ubuntu-18-04). I tried installing .NET Core on Ubuntu, but got dependency errors. I then tried installing Mono, and although it took a few minutes, it worked fine. To run your code:

```ocaml
$ fsharpc euler1.fs -o euler1
Microsoft (R) F# Compiler version 10.2.3 for F# 4.5
Copyright (c) Microsoft Corporation. All Rights Reserved.
$ mono euler1
Euler1 = 233168
$
```