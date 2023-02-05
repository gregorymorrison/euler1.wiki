[Perl](http://www.perl.org/) was at one time a revolutionary language, but language fashion has left this workhorse, introduced in 1987, somewhat behind. More recent advances, such as the [JVM](http://en.wikipedia.org/wiki/Java_virtual_machine), mainstream [OOP](http://en.wikipedia.org/wiki/Object-oriented_programming), and [Python](https://github.com/gregorymorrison/euler1/wiki/python)/[Ruby](https://github.com/gregorymorrison/euler1/wiki/ruby) with their fancy-schmancy stack traces and [REPLs](http://en.wikipedia.org/wiki/Read–eval–print_loop), have caught our attention, but I thought I'd try my hand at some old-skool coding. I'm glad I did, because this version of [Euler1](http://projecteuler.net/problem=1) is clear, concise, and took maybe an hour to write:

```perl
#!/usr/bin/perl
# Euler1 in Perl

sub euler1 {
    my @array = (0..shift);
    my $sum = 0;
    foreach (@array) {
        if ($_ % 3 == 0 or $_ % 5 == 0) {
            $sum += $_;
        }
    }
    return $sum;
}
print euler1(999);
```

Perl has some weird constructs. Variables are defined with keyword my, and variables passed in are contained in the array shift. Also, I hate sigils...

Perl should already be installed on any Linux machine. And Perl is easy to execute - simply call your script:

```bash
$ ./euler1.pl
233168
```