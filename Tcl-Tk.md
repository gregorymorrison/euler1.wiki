[Tk](http://en.wikipedia.org/wiki/Tk_(framework)) is a platform-independent GUI library introduced in the mid '90s, originally for [Tcl](http://en.wikipedia.org/wiki/Tcl) although bindings for it have been written for many other languages. Here I've extended my version of [Euler1](http://projecteuler.net/problem=1) in Tcl, adding the simplest possible Tk GUI - a button that displays the solution. When you click the button, the program exits:

```tcl
#!/usr/bin/wish
# Euler1 in Tcl/Tk

proc euler1 {n} {
    set sum 0; set i 0 

    while {$i < $n} {
        if {$i%3==0 || $i%5==0} {
            set sum [expr $sum+$i]
        }
        incr i
    }

    return $sum
}

button .btnEuler -text [euler1 1000] -command { exit }
pack .btnEuler
```

To run, simply call your script:

```bash
$ euler1.tk
```

And here is the result:
