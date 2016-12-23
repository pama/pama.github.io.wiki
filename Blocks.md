Blocks are one of the most Ruby powerful features.

A block is a set of ruby expressions placed between **do** and **end** keywords. The code between **do** and **end** is the body of the block:

```ruby
do
  puts 'Hello World!'
end
```

Blocks may not stand alone, they need to be attached to, or associated with, a method call:

``` ruby
3.times do
  print "Hello "
end
```

A block can also be delimited with curly braces, and its commonly used when we just have one line of code: 

``` ruby
3.times { print "Hello " }
```

Note, however, that a block is not a method parameter. We can add parenthesis to the method name and the block comes after the method:

``` ruby
3.times() do
  print "Hello "
end
```

## A Use case

Integer class has an instance method [times](http://ruby-doc.org/core-2.3.1/Integer.html#method-i-times) that behaves like a loop. Lets see it in action:

``` ruby
3.times do
  print "Hello "
end
```

That will print:

```
Hello Hello Hello
```

Reading the documentation we can learn that times method <u>runs the code block</u> 3 times, and at the end of the method it returns 3.

``` ruby
returned_value = 3.times do
  puts "Hello"
end

puts "The returned value is #{returned_value}"
```

That prints:

```
Hello
Hello
Hello
The returned value is 3
```

Even though both do/end and curly braces blocks perform the same iteration, there is a precedence difference that you should be aware of. Lets add a puts method before both iterations and see what happens:

``` ruby
# example 1
puts 3.times do
  print 'Hello '
end

# example 2
puts 3.times { puts 'Hello' }
```

The first example will print something similar to:

```
#<Enumerator:0x007fd884024518>
```

And the second example will print:

```
Hello
Hello
Hello 
3
```

You might be surprised not seeing the block code being executed in the first example. That happens because the code is actually interpreted as:

``` ruby
puts(3.times) do
  print 'Hello '
end
```

The block is associated with the [puts](http://ruby-doc.org/core-2.3.1/Kernel.html#method-i-puts) method that doesn't interact with blocks, and as such, the block is silently ignored.

As stated in the [times](http://ruby-doc.org/core-2.3.1/Integer.html#method-i-times) documentation, when a block is not given, an Enumerator is returned. The puts prints that Enumerator that is sent to puts as a parameter.

In the second example, the block code is executed because it's being interpreted as:

``` ruby
puts( 3.times { puts 'Hello' } )
```

## Block parameters

The `times` method can pass the iteration number to the block. That is possible through a block parameter, that comes after the **do** keyword. Block parameters are surrounded by pipes:

``` ruby
3.times do |i|
  print i
end
# => 012
```

And if we have more than one, they are separated by comma:

``` ruby
h = { "a" => 100, "b" => 200 }
h.each {|key, value| puts "#{key} is #{value}" }
```

## Interacting with block of code

Methods can invoke the block that is attached to itself:

``` ruby
def my_method
  yield
end

my_method do
  puts 'I was called'
end
```

The **yield** keyword invokes the block code. And the program prints:

```
I was called
```

## Procs and Lambdas

Blocks are syntactic structures, and as such, they are not objects and can't be manipulate as objects.