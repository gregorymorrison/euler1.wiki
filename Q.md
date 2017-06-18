Q, introduced in 1991, is a programming language designed to manipulate mathematical equations. Its author, Albert Gräf, has since updated it with a more full-featured replacement, the language Pure. Here is an example of Euler1 in Q using a list comprehension:

#!/usr/bin/q -c main
// Euler1 in Q 

euler1 N = sum [X : X in [1..N], (X mod 3 = 0) or else (X mod 5 = 0)];

main = write (euler1 999);
Q has full support for functional operations. Here’s an example using the canonical functions map, filter, and fold. Map’s only purpose here obviously is for illustration, since it returns itself. It also demonstrates use of lambda - an anonymous inline function using the \ operator, and function composition, where we chain together our three functions with the . operator:

#!/usr/bin/q -c main
// Euler1 in Q 

myMap    Xs = map id Xs;
myFilter Xs = filter (\X.(X mod 3 = 0) or else (X mod 5 = 0)) Xs;
myFold   Xs = foldl (+) 0 Xs;

euler1 N = (myFold.myFilter.myMap) [1..N];

main = write (euler1 999);
Notice that we are not maintaining any state to solve our problem. No loops, no variables, no mutable state - only function application. We simply call map, filter, and fold, and get the solution. This is an important part of the solution of the concurrency problem – how do you keep threads from stepping on each other’s states? By eliminating mutable state!

Next is a functional version that uses tail recursion with an accumulator. One of the main points here is that the function euler is deterministic – it will always return the same output for a given input. This is accomplished in part by the absence of any variable manipulation – there are instead only functions which return values. The other main point is that this recursion uses tail call optimization – it’s written in such a way that an intelligent compiler can optimize its stack usage to be O(n) instead of O(n!). In English, this means that your program will probably not crash even for hugely recursive calls.

#!/usr/bin/q -c main
// Euler1 in Q 

mod_3_5 N = N if N mod 3 = 0;
          = N if N mod 5 = 0;
          = 0;

euler 0 Acc = Acc;
euler N Acc = euler (N-1) (Acc+N)  if mod_3_5 N;
            = euler (N-1)  Acc     otherwise;

euler1 N = euler N 0;

main = write (euler1 999);
Here, our function euler  takes two parameters, but we wrap it in an outer function using the with keyword so that we can expose a simpler signature euler1 having only one parameter. Unlike imperative languages, which require each function to have a unique signature, Q allows multiple instances having the same signature. The runtime uses pattern matching and guards to resolve which instance to call. When a function is called, the runtime checks all functions with a given name, and starting at the top of the code and working down, it finds the first function that matches and executes that. Obviously then, you'll need to order your functions from most restrictive to least.

With pattern matching, not only does the runtime match parameter types, but it matches parameter values. If the first parameter has value 0, it calls the first function, else it calls the second. Obviously, the version with 0 needs to be listed first; if the version with n was listed first, the runtime would always choose it:

euler 0 Acc = Acc;
euler N Acc = euler (N-1) (Acc+N)  if (N mod 3 = 0) or else (N mod 5 = 0);
Guards are additional checks against parameters. Here a guard is added to assert that n be divisible by 3 and 5. Again, obviously, this version must be listed first:

mod_3_5 N = N if N mod 3 = 0;
          = N if N mod 5 = 0;
          = 0;
Q's native data structure is the linked list. Here's an example where we work with lists. Let's modify the internal euler above to take two arguments - a list of functions and a list of ints. Each recursive call to euler will peel off another function from the list and apply it to the ints. Here, the first version of euler matches an empty list of functions, and whose job is to simply return the last calculated value. The function list in the other version is symbolized as [F|Fs], where F matches the first item in the list, and Fs matches to the rest of the list:

#!/usr/bin/q -c main
// Euler1 in Q 

myMap    Xs = map id Xs;
myFilter Xs = filter (\X.(X mod 3 = 0) or else (X mod 5 = 0)) Xs;
myFold   Xs = foldl (+) 0 Xs;

euler []     X  = X;
euler [F|Fs] Xs = euler Fs (F Xs);

euler1 N = euler [myMap,myFilter,myFold] [1..N];

main = write (euler1 999);
Here’s another version using a Quicksort-based algorithm. Here we recursively break the list up in half and then reassemble it. Instead of sorting each half, though, we’ll filter the pivot value, converting it to 0 if it’s not divisible. Here, euler returns euler calculated on the half of the list before the pivot element, euler calculated on the half of the list after the pivot element, and the pivot element or 0, all added together. It demonstrates some of Q's string operations such as slicing:

#!/usr/bin/q -c main
// Euler1 in Q 

mod_3_5 N = N if (N mod 3 = 0);
          = N if (N mod 5 = 0);
          = 0;

// the midpoint of the list
mid  Xs = trunc(#Xs / 2);
// return a value for the midpoint element
val  Xs = mod_3_5 (Xs ! mid Xs);
// plus euler on the first half of the list
pre  Xs = sub Xs 0 ((mid Xs)-1);
// plus euler on the last half of the list
post Xs = sub Xs ((mid Xs)+1) (#Xs);

euler [] = 0;
euler Xs = euler(pre Xs) + (val Xs) + euler(post Xs);

euler1 N = euler [1..N];

main = write (euler1 999);
I'm a little concerned with this version's efficiency - you can see that for every call to euler xs, mid xs gets called three times - by pre, val, and post. I can't put it in a local variable since I only have a collection of functions. I'm not sure how the compiler or runtime will optimize this.

Here’s one more – an elegant algorithm based on an observation by little Carl Friedrich Gauss – http://blog.smoothfriction.nl/archive/2011/01/23/powershell-fun-project-euler-1-gauss-being-smart.aspx. It operates in O(1) constant time. Don’t sweat it if this seems inscrutable; click the blog link above for an explanation.

#!/usr/bin/q -c main
// Euler1 in Q 

mySum Size N = trunc (N * (floor(Size/N)^2 + floor(Size/N)) / 2);

euler1 N = mySum N 3 + mySum N 5 - mySum N 15;

main = write (euler1 999);
Q has more interesting math-oriented functionality, like full support for matrix operations and a macro system that does symbol substitution instead of the traditional textual substitution.

The weirdest part of Q is its support for undefined symbols. The runtime lets you define algebraic formulas with undefined symbols on the right-hand side. This isn't allowed in imperative languages, but Q is perfectly happy dealing with the abstract. Here, we define function foo equal to the sum of some undefined symbols, and when we ask the runtime for foo's value, it returns an equation:

==> foo = a + b + c;
foo=a+b+c

==>
So be careful - if you try to pass the wrong type to a function, its pattern matching will see that no function signature exists with that type, the runtime will simply create a new symbol (symbolic) instance of that signature. The new symbol has no value, but the runtime doesn't care! Expect to pull out some of your hair wondering why your program doesn't produce expected results. Actually, like most new languages, Q has a great REPL for debugging that you're going to want to make friends with.

Overall, I had a lot of fun with Q and would recommend it for those looking to expand their horizons. To kick the tires on the language and run your program from the command-line, simply yum-install q, then pass your file as an argument to the runtime as well as a function to call:

$ q euler1.q -c main
233168()
$