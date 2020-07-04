[C++](http://en.wikipedia.org/wiki/C%2B%2B) is one of the most popular [object-oriented](http://en.wikipedia.org/wiki/Object-oriented_programming) languages. It debuted in 1983 and is a superset of the [C](https://github.com/gdm9000/euler1/wiki/C) language, with the addition of OOP. I wanted to write a representative version of [Euler1](http://projecteuler.net/problem=1) in C++, but I failed. It turns out that this is a stupid idea - [OOP](http://en.wikipedia.org/wiki/Object-oriented_programming) is just overkill for what is essentially a simple function. There is no benefit to construing a simple function in terms of classes. This is the problem with languages like [Java](http://https://github.com/gregorymorrison/euler1/wiki/java) and [Haskell](http://https://github.com/gregorymorrison/euler1/wiki/haskell/) that rigidly enforce purity - there will always be edge cases that require you to subvert the paradigm.

Anyway, here is my attempt - a class with members, a constructor, and a method. Obviously overkill, but it is cleanly defined. I haven't done C++ in years although I know it well, so it took me maybe 10 minutes to write the following:

```c++
// Euler1 in C++
#include <iostream>

class Euler1 {
    private:
        int size;
        int result;

    public:
        Euler1(int _size) {
            size = _size;
            result = 0;
        }

        int solve() {
            for (int i=0; i<size; i++) {
                if (i%3==0 || i%5==0) {
                    result += i;
                }
            }
        }

        int getResult() {
            return result;
        }
};

int main () {
    Euler1 euler1(1000);

    euler1.solve();

    std::cout << euler1.getResult();
    return 0;
}
```

To run this, I used the venerable [GCC](http://gcc.gnu.org/) compiler. Compile to object code, enable execute permissions on the resultant object file, then execute:

```bash
$ g++ euler1.cpp -o euler1 
$ chmod 777 euler1
$ ./euler1.exe
233168
```