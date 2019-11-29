[Awk](http://en.wikipedia.org/wiki/AWK) is a mini language meant for text processing on [Unix](http://en.wikipedia.org/wiki/Unix). It debuted in 1977, and was designed for small-but-powerful single-line uses, though it has the ability to extend it with [C](http://gdm9000.wordpress.com/2011/10/18/c/)-style logic. Its design is pretty simple, with three sections to organize your code - a BEGIN setup, a body, and an END teardown. In my first attempt at [Euler1](http://projecteuler.net/problem=1) and first program with Awk, I found you could simply copy C idioms verbatim. Of course, this is very un-Awk-like, but it works and illustrates structure:

```awk
#!/bin/awk -f
# Euler1 in AWK

BEGIN {sum = 0}
{
    for (i = 1; i<1000; i++) {
        if (i%3==0 || i%5==0) {
            sum += i;
        }
    }
}
END {print sum}
```

Awk scripts require input to process, so to run _Euler1_ we need to pipe it some dummy input. Awk iterates through the input and performs an action for each line, so make sure your dummy input only has one line. Awk takes this as program arguments which I then ignore and simply use C-style constructs to print the solution to the console. Here's the result:

```bash
$ echo . | ./euler1.awk
233168
```

My second attempt at Euler1 is more idiomatic of Awk. Here I feed it a list of integers. Awk evaluates some output for each line, updating a global variable. Finally in Awk's teardown section, it outputs the result:

```awk
#!/bin/bash
# Euler1 in AWK

seq 999 | awk '{if ($1%3==0 || $1%5==0) sum+=$1} END{print sum}'
```

Note here that since we are piping the result of _seq_ into _awk_, we don't need to pipe _echo_ into the script, so I've simply added _bin/bash_ as a shebang and run it as a normal file.

My initial impression of this language was, 'Why do I need to learn yet another scripting language?' I had thought that Awk was just another obsolete language. And yet, this turned out to be the most compact version of _Euler1_ so far - only 57 bytes! It took me a couple of hours to write this, having no previous knowledge of Awk. I am very impressed with the power I see here, and I look forward to rocking it old-skool with Awk in the future.