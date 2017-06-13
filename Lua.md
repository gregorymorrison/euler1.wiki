Lua, introduced in 1993, is renowned for its accessibility and simplicity; it's used primarily as an embedded scripting language. It's supposed to be highly optimized for speed.

My version of Euler1 here is straight out of the imperative school - it looks just like JavaScript, Java, VBScript... It's so familiar that it literally took me only 15 minutes to bang this out with no prior knowledge of this language. It's actually disappointingly verbose for what it is, but I can't complain about the development time:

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
I look forward to investigating this language further. To install on Fedora, yum install lua. Then to execute, simply call your script:

$ ./euler1.lua
233168