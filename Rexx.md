[Rexx](http://en.wikipedia.org/wiki/REXX), introduced in 1979, is a scripting language. I really don't know much about it; I was able to bang this version of [Euler1](http://projecteuler.net/problem=1) out in about 15 minutes:

```pascal
/* Euler1 in Rexx */

SAY Euler1(1000)
EXIT

Euler1:
    PROCEDURE
    PARSE ARG size
    retval = 0
    DO i = 1 TO size-1
        IF i//(3)==0 THEN
            retval = retval + i
        ELSE IF i//5==0 THEN
            retval = retval + i
    END
    RETURN retval
```

And here is a version using [OOP](http://en.wikipedia.org/wiki/Object-oriented_programming). Yes, I know it's contrived; cut me some slack - this problem is too simple to lend itself to OOP cleanly. This is very much like OOP in other languages - just with different syntax. The constructor is defined with the keyword _init_, and a string representation of self with keyword string, analogous to [Java's toString](http://docs.oracle.com/javase/1.4.2/docs/api/java/lang/Object.html#toString%28%29). Messages are passed using a tilde, as in the dot operator in C++/Java/C#. And the keyword _EXPOSE_ is used to declare that class-level members are to be used instead of local variables, analogous to _self_ or _this_ in other OO languages. It took me maybe 45 minutes to figure out this example:

```pascal
/* Euler1 in Rexx */

euler = .Euler1~new(1000)
euler~solve
SAY euler
EXIT

::CLASS Euler1
    ::ATTRIBUTE size
    ::ATTRIBUTE result

    ::METHOD init
        EXPOSE size
        USE ARG size

    ::METHOD solve
        EXPOSE size result
        result = 0
        DO i = 1 TO size-1
            IF i//(3)==0 THEN
                result = result + i
            ELSE IF i//5==0 THEN result = result + i
        END

    ::METHOD string
        EXPOSE result
        RETURN result
```

For these examples, I used [Open Object Rexx](http://www.oorexx.org/). _Yum-install rexx_ and _rexx-devel_. Then simply invoke Rexx's interpreter, passing it your script as an argument. Rexx doesn't care if you add the file extension or not:

```bash
$ rexx euler1
233168
```