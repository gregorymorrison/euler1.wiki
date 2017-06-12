I had a semester of <a href="http://en.wikipedia.org/wiki/Ada_(programming_language)">Ada</a> way back when I started programming. This language was introduced back in 1980. I didn't think I'd remember much of it, but surprisingly writing this felt like putting on a pair of old shoes. It is about as unsexy as languages get - everything is explicit, but the compiler also holds your hand with great error messages. Here is <a title="Euler1" href="http://projecteuler.net/problem=1">Euler1</a> in Ada:

```ada
-- Euler1 in Ada
with Ada.Integer_Text_IO;

procedure Euler is

    function Euler1(size : in Integer) return Integer is
        result: Integer;
    begin
        result := 0;
        for i in 1..size-1 loop
            if i mod 3 = 0 or i mod 5 = 0 then
                result := result + i;
            end if;
        end loop;
        return result;
    end Euler1;

begin
    Ada.Integer_Text_IO.Put (Integer( Euler1(1000) ));
end Euler;
```

If you haven't tried this language before, it's worth giving it a chance. It produces very robust code, and has some great modern features like concurrency support. And it runs screamingly fast. I used the <a href="http://en.wikipedia.org/wiki/GNAT">GNAT</a> compiler to run this code, which also runs screamingly fast on this code. Just compile and execute:

```bash
    $ gcc -c euler.adb gnatbind -x euler.ali gnatlink euler.ali 
    $ ./euler1
    233168
```

You can clone the source [here](https://github.com/gdm9000/euler1/blob/master/ada).