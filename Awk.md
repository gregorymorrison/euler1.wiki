[Awk](http://en.wikipedia.org/wiki/AWK) is a mini language meant for text processing on [Unix](http://en.wikipedia.org/wiki/Unix). It debuted in 1977, and was designed for small-but-powerful single-line uses, though it has the ability to extend it with [C](http://gdm9000.wordpress.com/2011/10/18/c/)-style logic. Its design is pretty simple, with three sections to organize your code - a BEGIN setup, a body, and an END teardown. In my first attempt at [Euler1](http://projecteuler.net/problem=1) and first program with Awk, I found you could simply copy C idioms verbatim. Of course, this is very un-Awk-like, but it works and illustrates structure:

```awk
#! /usr/bin/awk -f
# Euler1 in AWK

BEGIN {sum = 0}
{
    for (i = 1; i<1000; i++) {
        if (i%3==0 || i%5==0) {
            sum += i;
        }
    }
}
END {print "euler1 = " sum}
```

Awk scripts require input to process, so to run _Euler1_ we need to pipe it some dummy input. Awk iterates through the input and performs an action for each line, so make sure your dummy input only has one line. Awk takes this as program arguments which I then ignore and simply use C-style constructs to print the solution to the console. Here's the result:

```bash
$ echo . | ./euler1.awk
233168
```

My second attempt at Euler1 is more idiomatic of Awk. Here I feed it a list of integers. Awk evaluates some output for each line, updating a global variable. Finally in Awk's teardown section, it outputs the result. Note here that since we are piping the result of _seq_ into _awk_, we don't need to pipe _echo_ into the script, so I've simply added _bin/bash_ as a shebang and run it as a normal file:

```awk
#! /bin/bash
# Euler1 in AWK

seq 999 | awk '{if ($1%3==0 || $1%5==0) sum+=$1} END{print sum}'
```

My initial impression of this language was, 'Why do I need to learn yet another scripting language?' I had thought that Awk was just another obsolete language. And yet, this turned out to be the most compact version of _Euler1_ so far - only 57 bytes! It took me a couple of hours to write this, having no previous knowledge of Awk. 

Does Awk support user-defined functions? Yup. Here is the first example written using a standalone function. Notice that I put my function before the standard awk sections, and I call euler() in the BEGIN section:

```awk
#! /usr/bin/awk -f
# Euler1 in AWK

function euler(n) {
    sum = 0
    for (i = 1; i < n; i++) {
        if (i%3==0 || i%5==0) {
            sum += i;
	}
    }
    return sum
}

BEGIN { print "euler1 = " euler(1000) }
```

Note that this time we put our call in the BEGIN section. This work is done before awk iterates through what is passed in, and there is no awk iteration here. So we do not pipe _echo_ nonsense to awk before running it - as a matter of fact, if we did, it would lock awk in an endless loop. Likewise, if we put our code in awk's middle section and did not pass it input, it would also lock up. So this time we must run it as a standard executable:

```bash
$ ./euler1.awk
233168
```

Here's a functional version that uses [tail recursion](http://stackoverflow.com/questions/33923/what-is-tail-recursion) with an accumulator. One of the main points here is that the function _euler()_ is [deterministic](http://en.wikipedia.org/wiki/Deterministic_algorithm) - it will always return the same output for a given input. This is accomplished in part by the absence of any variable manipulation - there are instead only functions which return values. The other main point is that this recursion uses tail call optimization - it's written in such a way that an intelligent compiler can optimize its stack usage to be [_O(n) instead of O(n!)_](http://en.wikipedia.org/wiki/Big_O_notation). In English, this means that your program will probably not crash even for hugely recursive calls.

```awk
#! /usr/bin/awk -f
# Euler1 in AWK

function euler(n, acc) {
    if (n == 1) {
        return acc;
    } else if (n%3==0 || n%5==0) {
        return euler(n-1, acc+n);
    } else {
        return euler(n-1, acc);
    }
}

function euler1(n) {
    return euler(n, 0);
}

BEGIN { print "euler1 = " euler1(999) }
```

Here’s [one more](http://blog.smoothfriction.nl/archive/2011/01/23/powershell-fun-project-euler-1-gauss-being-smart.aspx) – an elegant algorithm based on an observation by little Carl Friedrich Gauss. It operates in [O(1) constant time](http://en.wikipedia.org/wiki/Time_complexity). Don’t sweat it if this seems inscrutable; click the blog link above for an explanation.

```awk
#! /usr/bin/awk -f
# Euler1 in AWK

function mySum (n, size) {
    return (int(size/n)^2 + int(size/n)) * n / 2;
}

function euler(size) {
    return mySum(3, size) + mySum(5, size) - mySum(15, size);
}

BEGIN { print "euler1 = " euler(999) }
```

I've been very impressed with the power I see here, and I look forward to rocking it old-skool with Awk in the future.