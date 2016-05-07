I had a semester of <a href="http://en.wikipedia.org/wiki/Ada_(programming_language)">Ada</a> way back when I started programming. This language was introduced back in 1980. I didn't think I'd remember much of it, but surprisingly writing this felt like putting on a pair of old shoes. It is about as unsexy as languages get - everything is explicit, but the compiler also holds your hand with great error messages. Here is <a title="Euler1" href="http://projecteuler.net/problem=1">Euler1</a> in Ada:

   	-- Euler1 in Ada
	with Ada.Integer_Text_IO;

	procedure Euler1 is

	    function Euler(size : in Integer) return Integer is
		result: Integer;
	    begin
		result := 0;
		for i in 1..size-1 loop
		    if i mod 3 = 0 or i mod 5 = 0 then
		        result := result + i;
		    end if;
		end loop;
		return result;
	    end Euler;

	begin
	    Ada.Integer_Text_IO.Put (Integer( Euler(1000) ));
	end Euler1;

If you haven't tried this language before, it's worth giving it a chance. It produces very robust code, and has some great modern features like concurrency support. And it runs screamingly fast. I used the GNAT compiler to run this code, which also runs screamingly fast on this code. Just compile and execute:

    $ gcc -c euler.adb gnatbind -x euler.ali gnatlink euler.ali 
    $ ./euler1
    233168
