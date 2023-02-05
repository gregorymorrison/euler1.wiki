[Ruby](http://www.ruby-lang.org/), introduced in 1995, is a simple, dynamic, strongly typed, multiparadigm language language that gets compared often to [Python](https://github.com/gregorymorrison/euler1/wiki/python). Both serve the same niche, so pick one or the other to learn. I expected that getting a version of [Euler1](http://projecteuler.net/problem=1) in Ruby up and running would be an easiest case, which it turned out to be.

```ruby
#!/usr/bin/ruby
# Euler1 in Ruby
 
def euler1(x)
    (0...x).select{|i| i if i%3==0 or i%5==0}.inject{|retval,j| retval+j}
end
 
puts euler1(1000)
```

Notice that in Ruby, operations tend to be chained together. Another interesting aspect of Ruby is its blocks, e.g.: ```inject{|retval,j| retval+j}```

Here it is again, for versions of Ruby 1.8.7+  that support the new ```.inject(:+)``` syntax. Note the concision here - an IO statement, a loop, a condition, and an accumulator, all in one line - very nice!

```ruby
puts (0...1000).select{|x| x if x%3==0 or x%5==0}.inject(:+)
```

Ruby may already be installed on your Linux box. If not, on Fedora simply _yum install ruby_. Then to execute our Ruby script, simply call it:

```bash
$ ./euler1.rb
233168
$
```