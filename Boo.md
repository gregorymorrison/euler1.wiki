[Boo](http://boo.codehaus.org/) is a statically-typed [object-oriented](http://en.wikipedia.org/wiki/Object-oriented_programming) language for the [.NET](http://msdn.microsoft.com/netframework) runtime introduced in 2003. Its syntax is inspired by [Python](http://python.org/). It comes with a compiler, an interpreter, and a shell.

Time to play! Let's see if it will run any of my [Python Euler1 examples](https://github.com/gdm9000/euler1/wiki/Python)? The first one only required me to change _xrange_ to _range_, and declare _x_'s type. Hooray!

```python
#!/usr/bin/booi 
# Euler1 in Boo

def euler1(x as int):
    result = 0

    for i in range(x):
        if i%3==0 or i%5==0:
            result += i

    return result

print euler1(1000)
```

This next example took me a little bit to get to work. I couldn't find any functions for _sum_ or _reduce_, so I had to write my own. Hmm... It also required me to figure out Boo's casting mechanism:

```python
#!/usr/bin/booi 

def sum(ls):
    retval = 0
    for l in ls:
        retval += l cast int
    return retval

def euler1(n as int):
    i = 0
    while i < n:
        if i%3==0 or i%5==0:
            yield i
        i += 1

print sum(euler1(1000))
```

The next illustrates some of the differences in OOP between Python and Boo. In Boo, the class keyword _self_ is not required. And a naming convention is enforced on member variables, which changes how getters and setters are implemented:

```python
#!/usr/bin/booi 

class Euler1:
    [Property(Size)]
    _size as int

    [Getter(Result)]
    _result = 0

    def solve():
        for i in range(_size):
            if i%3==0 or i%5==0:
                _result += i

euler1 = Euler1(Size:1000)
euler1.solve()
print euler1.Result
```

I had to make substantial changes to get the next example to work. Boo doesn't do [Functional](http://en.wikipedia.org/wiki/Functional_programming) very well at all:

```python
#!/usr/bin/booi 

myMap = def(size as int): return [x for x in range(size)]
myFilter = def(ints): return [x for x in ints if x cast int%3==0 or x cast int%5==0]
def myReduce(ls):
    retval = 0
    for l in ls:
        retval += l cast int
    return retval

print myReduce(myFilter(myMap(1000)))
```

Boo has optional [duck typing](http://en.wikipedia.org/wiki/Duck_typing), [list comprehensions](http://en.wikipedia.org/wiki/List_comprehensions), and [generators](http://wiki.python.org/moin/Generators). It's hard to believe that Boo wouldn't have a sum function built in  :(

```python
#!/usr/bin/booi 

def sum(ls):
    retval = 0
    for l in ls:
        retval += l cast int
    return retval

euler1 = def(size): return sum(x for x in range(size) if x cast int%3==0 or x cast int%5==0)

print euler1(1000)
```

And Boo doesn't support [tail recursion](http://paulbarry.com/articles/2009/08/30/tail-call-optimization) at all, [apparently](http://old.nabble.com/recursion-in-boo-td16902627.html). Still, it does have the .NET libraries available. And Boo ships with a compiler, an interpreter, and an interactive shell.

I tried playing with the shell, _booish.exe_, but it didn't seem to handle exceptions like a [REPL](http://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop) should; any errors would crash booish and drop me back to the prompt. Maybe you'll have better luck with it  :(

To run these examples, simply call them - they will be executed by Boo's interpreter, _booi.exe_.

```bash
$ euler1.boo
233168
```

You can also compile them using Boo's compiler, _booc.exe_:

```bash
$ booc euler1.boo
Boo Compiler version 0.9.4.9 (2.10.6 (mono-2-10/378032b Thu, Dec 08, 2011 21:45:06))

$ euler1
233168
```