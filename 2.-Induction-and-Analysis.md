### Inductive Types

As well as defining our own functions, we can define our own types. The simplest type to define is an enumeration:

```
type Suit = cases
    Clubs
    Diamonds
    Hearts
    Spades
```

The `Suit` type above has four *data constructors*, admitting values `Clubs : Suit`, `Diamonds : Suit`, `Hearts : Suit` and `Spades : Suit`. 

Data constructors can optionally take an argument, allowing the creation of more complex types:

```
type Rank = cases
    Ace
    Numbered Int
    Jack
    Queen
    King
```

Using the data constructor `Numbered` we can construct values like `Numbered 10 : Rank`.

Finally, types can be defined with a single data constructor:
```
type Card = Card (Rank, Suit) 
```

Putting this all together, we can make some `Card` values, like `Card (Ace, Spades)` and `Card (Numbered 5 : Hearts)`.


<br>

### Patterns

As we have seen, function arguments can be bound to variables  (as in `succ n = n + 1`) or pairs of variables (as in `add (x, y) = x + y`). In general, any *pattern* of the correct type can be used. Patterns can also include literal values and data constructors.

In addition to defining functions, patterns are used to perform *case analysis*. This is where a particular alternative is chosen based on the pattern an expression matches.


<br>

#### Case Of

In a `case ... of ...` expression, the value of the expression between the `case` and `of` is matched against a sequence of alternatives.

For example if `suit = Spades` then the value of the below expression is `"♠"` :

```
case suit of
    Clubs     -> "♣"
    Diamonds  -> "♦"
    Hearts    -> "♥"
    Spades    -> "♠"
```


Patterns in a `case` expression may overlap, in which case the first match is used. There is also the *hole pattern* `_`, which simple stands for an unnamed variable. Knowing these  things, we can step it up a notch by testing if two ranks are equal:
```
case (rank1, rank2) of
    (Ace        , Ace        ) -> True
    (King       , King       ) -> True
    (Queen      , Queen      ) -> True
    (Jack       , Jack       ) -> True
    (Numbered n1, Numbered n2) -> n1 == n2
    (_          , _          ) -> False
```
 

<br>

#### Cases

A `cases ...` expression is simply shorthand for `\x -> case x of ...`. This is useful for functions which immediately perform case analysis:

```
factorial : Int -> Int
factorial = cases
    0 -> 1
    n -> n * factorial (n - 1)
```


<br>

#### If Then Else

When performing case analysis on `Bool`, the equivalent `if ... then ... else ...` expression can be used.

For example, these two implementations of `min : (Int, Int) -> Int` are equivalent:

```
min (x, y) = case x < y of
    True  -> x
    False -> y
```

```
min (x, y) = if x < y then x else y
```

<br>

### Switch*

A `switch` expression is a way of selecting from a list of alternatives, using boolean expressions in place of patterns:
```
sign : Int -> Int
sign n = switch
    n < 0  -> -1
    n == 0 ->  0
    n > 0  -> +1
```