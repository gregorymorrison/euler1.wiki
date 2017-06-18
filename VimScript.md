Vim, everybody's favorite text editor, has a scripting component that lets you bend it to your will. Oddly, this language seems not to have a formal name - Vim's official documentation refers to it as merely as "vim script", while others have dubbed it VimL. Vim script is not a large, complex language, since it's merely meant to extend Vim. And much of it is simple, Basic-like Procedural declarations. Here is a simple version of Euler1:

#!/usr/local/bin/vimsh
" Euler1 in VimL

function! g:Euler1(size)
    let s:result = 0

    for i in range(1, a:size)
        if i % 3 == 0 || i % 5 == 0
            let s:result += i
        endif
    endfor

    return s:result
endfunc

:echo g:Euler1(999)
This should be pretty easy to read even for the uninitiated - it's simple Procedural code. One interesting twist visible here is its optional, built-in scoping operators - g: denotes global, s: denotes local to this script, and a: denotes arguments, among others.

Vim script is worth exploring because it's actually a fully-Turing-complete language. It has exception handling, list and dictionary data structures, and prototype-based object orientation. Vim exposes an elaborate collection of functions and properties to Vim script concerning documents, the editor, history, file system, OS environment, etc. Here's another annoyingly contrived version of Euler1 using an object prototype:

#!/usr/local/bin/vimsh
" Euler1 in VimL

" an object prototype (just a dictionary)
let Euler1 = {}

" the constructor
function! Euler1.New(size)
    let newObj = copy(self)
    let newObj.size = a:size
    return newObj
endfunc

" an instance method
function! Euler1.solve()
    let result = 0
    for i in range(1, self.size)
        if i % 3 == 0 || i % 5 == 0
            let result += i
        endif
    endfor
    let self.result = result
endfunc

" create an instance
let euler = Euler1.New(999)

:call euler.solve()

:echo euler.result
To run a Vim script, you first load your script as a file into Vim and execute it using the command ':so %'. Output gets displayed in Vim's command line. But what if you want to simply run it as a command-line script? I found a shell script, vimsh, that does just that - it feeds your file into Vim and outputs the results to the command line. There's even a Windows batch file version. It's a kind of hacky process involving temp files, but it works. It choked on the scoping operators from my first example, but when I removed them, all was copacetic. Simply add the shebang at the top of your file and execute it.

$ ./euler1.vimsh

233168

$