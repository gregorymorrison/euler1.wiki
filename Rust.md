[Rust](http://www.rust-lang.org/) is a systems-programming language, introduced in 2010 and sponsored by Mozilla. It prides itself on performance and safety (of both type- and concurrency-). It competes in the same space as languages such as [Go](https://golang.org/) and [D](https://dlang.org/). Let's try kicking the tires on Rust. Here is a simple iterative version of [Euler1](http://projecteuler.net/problem=1):

```rust
// Euler1 in Rust

fn euler1(n: i32) -> i32 {
    let mut retval: i32 = 0;

    for i in 0.. {
        if i >= n {
            break;
        }
        if i % 3 == 0 || i % 5 == 0 {
            retval += i;
        }
    }
    retval
}

fn main() {
    println!("Euler1 = {}", euler1(1000));
}
```

Here is one using the canonical functional functions, map/filter/fold. It took me like five minutes to write this, having no experience with Rust before:

```rust
// Euler1 in Rust

fn is_euler1(n: i32) -> bool {
    n%3 == 0 || n%5 == 0
}

fn euler1(n: i32) -> i32 {
    (1..n)
        .map(|n| n)
        .filter(|&n| is_euler1(n))
        .fold(0, |sum, x| sum + x)
}

fn main() {
    println!("Euler1 = {}", euler1(1000));
}
```

Here we can see that the return statement is implied - it returns the last value calculated. 

Here's a [functional](http://en.wikipedia.org/wiki/Functional_programming) version that uses [tail recursion](http://stackoverflow.com/questions/33923/what-is-tail-recursion) with an accumulator. One of the main points here is that the function _euler1(n, acc)_ is [deterministic](http://en.wikipedia.org/wiki/Deterministic_algorithm) - it will always return the same output for a given input. This is accomplished in part by the absence of any variable manipulation - there are instead only functions which return values. The other main point is that this recursion uses tail call optimization - it's written in such a way that an intelligent compiler can optimize its stack usage to be [_O(n) instead of O(n!)_](http://en.wikipedia.org/wiki/Big_O_notation). In English, this means that your program will probably not crash even for hugely recursive calls. 

```rust
// Euler1 in Rust

fn is_euler1(n: i32) -> bool {
    n%3 == 0 || n%5 == 0
}

fn euler1(n: i32, acc: i32) -> i32 {
    if n == 1 {
        acc
    } else if is_euler1(n) {
        euler1(n-1, acc+n)
    } else {
        euler1(n-1, acc)
    }
}

fn main() {
    println!("Euler1 = {}", euler1(1000));
}
```

Rust has pattern matching and guards:

```rust
// Euler1 in Rust

fn is_euler1(n: i32) -> bool {
    n%3 == 0 || n%5 == 0
}

fn euler1(n: i32, acc: i32) -> i32 {
    let x = n;
    match x {
        x if x == 1       => acc,
        x if is_euler1(x) => euler1(n-1, acc+n),
        _                 => euler1(n-1, acc)
    }
}

fn main() {
    println!("Euler1 = {}", euler1(1000));
}
```

Here's a different version - I simply generate three arrays of ints up to 999, one step 3, one step 15 starting at 5, and one step 15 starting at 10. This covers all the ints divisible by 3 or 5 with no overlaps, and we simply sum them all up. Cool!

```rust
// Euler1 in Rust

fn my_ints(i: i32, step: usize, n: i32) -> i32 {
    (i..n).step_by(step)
        .fold(0, |sum, x| sum + x)
}

fn euler1(n: i32) -> i32 {
    my_ints(0,3,n) + my_ints(5,15,n) + my_ints(10,15,n)
}

fn main() {
    println!("Euler1 = {}", euler1(1000));
}
```

Rust here is strict - it requires _step_ to be an unsigned int, while it requires n to be a signed int; I don't know why, either...

There are a couple of sandboxes that you can try Rust online with no installation. Here is the output from http://www.compileonline.com/compile_rust_online.php:

```bash
$ rustc euler1.rs
$ ./euler1
Euler1 = 233168
$
```

I chose to install Rust using [these directions](https://www.rust-lang.org/tools/install):

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
export PATH=~/.cargo/bin:$PATH
```

And here is the output from https://play.rust-lang.org/:

```bash
Standard Error
   Compiling playground v0.0.1 (file:///playground)
    Finished dev [unoptimized + debuginfo] target(s) in 0.60 secs
     Running `target/debug/playground`
Standard Output
Euler1 = 233168
```