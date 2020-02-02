[Lua](http://www.lua.org/), introduced in 1993, is renowned for its accessibility and simplicity; it's used primarily as an embedded scripting language. It's supposed to be highly optimized for speed.

My version of [Euler1](http://projecteuler.net/problem=1) here is straight out of the imperative school - it looks just like [JavaScript](http://gdm9000.wordpress.com/2011/10/15/javascript/), [Java](http://gdm9000.wordpress.com/2011/10/27/305/), [VBScript](http://en.wikipedia.org/wiki/VBScript)... It's so familiar that it literally took me only 15 minutes to bang this out with no prior knowledge of this language. It's actually disappointingly verbose for what it is, but I can't complain about the development time:

```lua
#!/usr/bin/lua
-- Euler1 in Lua

function euler(n)
    local retval = 0
    for i = 0, n do
        if i % 3 == 0 or i % 5 == 0 then
            retval = retval + i
        end
    end
    return retval
end

print (euler(999))
```

I look forward to investigating this language further. To install on Ubuntu, _apt-get install lua5.3_. Then to execute:

```bash
$ alias lua=/usr/bin/lua5.3
$ chmod +x euler1.lea
$ lua euler1.lua
233168
```