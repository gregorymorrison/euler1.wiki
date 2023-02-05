From [Wikipedia](http://en.wikipedia.org/wiki/Nemerle): _[Nemerle](http://nemerle.org/wiki/index.php?title=Main_Page) is a general-purpose high-level statically typed programming language for the [.NET](http://msdn.microsoft.com/en-us/netframework) platform. It offers [functional](http://en.wikipedia.org/wiki/Functional_programming), [object-oriented](http://en.wikipedia.org/wiki/Object-oriented_programming) and [imperative](http://en.wikipedia.org/wiki/Imperative_programming) features. It has a simple [C#](https://github.com/gregorymorrison/euler1/wiki/c#)-like syntax and a powerful [metaprogramming](http://en.wikipedia.org/wiki/Metaprogramming) system_. Nemerle, introduced in 2003, has optional typing, optional classes, optional functions. You can write your code in C# style, [ML](https://github.com/gregorymorrison/euler1/wiki/standard-ml/) style, etc.

I didn't have too bad a time writing this version of [Euler1](http://projecteuler.net/problem=1); it's a direct translation of my [Standard ML](https://github.com/gregorymorrison/euler1/wiki/ standard-ml) version. It took maybe an hour to get the compiler to stop complaining:

```ocaml
// Euler1 in Nemerle
using System.Console;

def Euler1(x: int, acc=0: int): int {
    match (x) {
      | 1             => acc
      | x when x%3==0 => Euler1(x-1, acc+x)
      | x when x%5==0 => Euler1(x-1, acc+x)
      | _             => Euler1(x-1, acc)
    }
};

WriteLine( Euler1(999) );
```

And here's an [OOP](http://en.wikipedia.org/wiki/Object-oriented_programming) version. I modified just enough of my first C# version to get it to compile. It's mostly the same, though by default member variables are constant and need to be declared mutable:

```ocaml
// Euler1 in Nemerle
using System.Console;

class Euler1 {
    mutable size : int;
    mutable result : int;

    public this(size : int) {
        this.size = size;
    }

    public solve() : void {
        this.result = 0;
        foreach (i in [1 .. size]) {
            when (i%3==0 || i%5==0) {
                this.result = this.result + i;
            }
        }
    }

    static Main() : void {
        def euler1 = Euler1(999);
        euler1.solve();
        WriteLine(euler1.result);
    }
}
```

To execute, I used [Mono](http://www.mono-project.com/Main_Page).  I simply used [Yum](http://fedoraproject.org/wiki/Yum) to install _mono-basic.i686_. Then, I compiled my code with Nemerle's compiler [ncc](http://nemerle.org/wiki/index.php?title=Compiling_programs) and executed it with _mono_:

```bash
$ ncc euler1.n

$ mono out.exe
233168