[VB.NET](http://en.wikipedia.org/wiki/Visual_Basic_.NET) was introduced in 2001 as a successor to [Visual Basic](http://en.wikipedia.org/wiki/Visual_Basic). I had had no prior experience with anything .NET, and was expecting a bit of a learning curve, but it took me five minutes to write this version of [Euler1](http://projecteuler.net/problem=1) - it looks just like VB6 of yore:

```vb
' Euler1 in VB.NET
Imports System

Public Module modmain

    Function Euler1 (size As Integer) As Integer
        For i As Integer = 1 to size
            If (i mod 3 = 0 or i mod 5 = 0) Then
                Euler1 = Euler1 + i
            End If
        Next
    End Function

    Sub Main()
        Console.WriteLine (Euler1(999))
    End Sub

End Module
```

To compile this code, I simply used [Yum](http://fedoraproject.org/wiki/Yum) to install [mono-basic](http://joysofprogramming.com/install-mono-basic-fedora-rhel/). Then, I compiled my code with [vbnc](http://webcache.googleusercontent.com/search?q=cache:ZdATrmWXi6oJ:linux.die.net/man/1/vbnc+&cd=2&hl=en&ct=clnk&gl=us). I couldn't find how to execute the resultant .exe, so I guessed and tried to execute it the same way I ran my [C#](http://gdm9000.wordpress.com/2011/11/05/c-2/) code - with the _mono_ runtime. Success!

```bash
$ vbnc euler1.vb
$ mono euler1.exe
233168
$
```