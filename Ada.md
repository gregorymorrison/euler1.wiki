<p>
I had a semester of <a href="http://en.wikipedia.org/wiki/Ada_(programming_language)">Ada</a> way back when I started programming. This language was introduced back in 1980. I didn't think I'd remember much of it, but surprisingly writing this felt like putting on a pair of old shoes. It is about as unsexy as languages get - everything is explicit, but the compiler also holds your hand with great error messages. Here is <a title="Euler1" href="http://projecteuler.net/problem=1">Euler1</a> in Ada:
</p>
```ada
-- Euler1_1 in Ada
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
end Euler_1;
```
<p>
One more example - I just found this elegant algorithm based on an observation by little Carl Friedrich Gauss here - <a href="http://blog.smoothfriction.nl/archive/2011/01/23/powershell-fun-project-euler-1-gauss-being-smart.aspx">http://blog.smoothfriction.nl/archive/2011/01/23/powershell-fun-project-euler-1-gauss-being-smart.aspx</a>. It operates in <a title="Time complexity" href="http://en.wikipedia.org/wiki/Time_complexity">O(1) constant time</a>. I tried it with 1 googol (1.0 x 10^<sup>100</sup>), and not only did Python actually handle this without choking, it took no measurable time to calculate! Don't sweat it if this seems inscrutable; click the blog link above for an explanation. Here is my version:
</p>
```ada
-- Euler1 in Ada
with Ada.Integer_Text_IO;

procedure Euler1_2 is

    function mySum(n : in Integer; size : in Integer) return Integer is
    begin
        return n * (((size/n) **2 + (size/n)) / 2);
    end mySum;

    function Euler(size : in Integer) return Integer is
    begin
	return mySum(3,size) + mySum(5,size) - mySum(15,size);
    end Euler;

begin
    Ada.Integer_Text_IO.Put (Integer( Euler(999) ));
end Euler1_2;
```
<p>
If you haven't tried this language before, it's worth giving it a chance. It produces very robust code, and has some great modern features like concurrency support. And it runs screamingly fast. I used the <a href="http://en.wikipedia.org/wiki/GNAT">GNAT</a> compiler to run this code, which also runs screamingly fast on this code. To install on Ubuntu,
</p>
```bash
$ apt-get install gnat
```
 
To compile and execute:

```bash
$ gnat euler1.adb
x86_64-linux-gnu-gcc-7 -c euler1.adb
x86_64-linux-gnu-gnatbind-7 -x euler1.ali
x86_64-linux-gnu-gnatlink-7 euler1.ali
$ ./euler1
    233168
$
```