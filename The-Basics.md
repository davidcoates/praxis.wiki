### Expressions and Types

Praxis is a statically typed language, meaning every expression has a type which is determined by the compiler before the program runs.


Here are some example expressions, each with a type `Int`, `Bool`, `Char`, or `String`:
```
5
6 * 7
True
True || False
not False
'a'
"abc"
"hello" == "hello"
```

Expressions which are ill-typed, such as `6 * True`, are reported by the compiler as an error.

We can write the type of an expression explicitly with a type annotation, such as `"hello" == "hello" : Bool`. Type annotations are usually omitted, but they can be added for clarity.


<br>

#### Tuples

Multiple expressions can be combined in to a tuple. Its type is a corresponding tuple of types:

```
("foo", 3 + 9, False) : (String, Int, Bool)
```

<br>

### Bindings

A binding is an expression bound to a name such as `x = 1 + 2`.  This name can then be used in later expressions like `x * 3`. All bindings are *immutable*, meaning their value does not change.



Similar to expressions, all bindings have a type which can optionally be written. When written, it's placed immediately before the binding:
```
x : Int
x = 1 + 2
```

As will be seen later, bindings can be declared locally using a `where` clause or `let ... in ...` expression.


<br>

### Functions

Functions are bindings with arguments. Here's a boring function which increments a number:

```
succ : Int -> Int
succ n = n + 1
``` 

Functions are applied with a space (not parentheses), so `succ 0` evaluates to `1`. Function application is right associative, so `succ succ 0` means `succ (succ 0)` which evaluates to 2.


<br>

#### Lambda Functions

Functions can be written without binding them to a name, such a function is called an *anonymous function* or a *lambda function*. 

For example, the above `succ` function can be written tersely as `\n -> n + 1`. Then `(\n -> n + 1) 0` evaluates to 1.


<br>


#### Curried Functions

A function with multiple arguments can use a tuple:
```
add : (Int, Int) -> Int
add (x, y) = x + y
```

This is called by passing a tuple of arguments, like `add (2, 7)`.


Alternatively,  such a function can be written in a *curried* style, a function which returns another function:

```
curried_add : Int -> (Int -> Int)
curried_add x = \y -> x + y
```

This function can be *fully applied* like `(curried_add 2) 7`, but has the added benefit that it can be *partially applied* like `curried_add 2`. This partial application gives a function which adds `2` to its argument.

We'll see in more detail later when partial application can be useful, but for now it's worth nothing that we can generally convert between the two styles using lambda functions:

```
curried_add = \x -> \y -> add (x, y)
```

```
add = \(x, y) -> (curried_add x) y
```

