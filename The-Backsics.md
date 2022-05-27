# Variables

to define a new variable, just type

```rust
let age = 0;
```

if you want to specify the type of a variable, you can easily do that

```rust
let name: string = "Bob";
```

A list of all backsic primitive datatypes can you find [here](https://github.com/Backseating-Committee-2k/Backlang/wiki/Primitive-DataTypes).

Variables by default are immutable, so you can't change their value. To make them mutable, define it like

```rust
let mut accelerator = 3.5;
```

# If Statements

If statements behave like how you would expect them to behave.

First, you write `if`, then the condition and at last one single statement or a block.
Do it like so:

```rust
if age >= 18 {
    // the person is older than 18 years
}
```

When the condition is false, you can also run code with the `else` keyword:

```rust
if age >= 18 {
    // the person is older than 18 years
} else {
    // person is younger than 18 years
}
```

# ForEach Loops

# While Loops

# Switch Statements

Our Switch Statements got a lot of rework from normal switch statements you see in other languages.
Normal features from the switch statement behave as expected:

```java
switch element {
    case value: { print("its the value"); break; }
    default: print("its not the value :c");
}
```

The example is great for one of our new features. Do you see how annoying it is that we had to use curly braces just because we need a break?
For these things, we can just type break before our case like so:

```java
switch element {
    break case value: print("its the value");
    default: print("its not the value :c");
}
```

But look! What if we want an `if` clause after the first `case` so that it only gets executed when the first `case` failed and couldn't break.
Yeah, _normally_ we would end the `switch`, then make the `if` statement and then put the `default` code in the `else` branch. But doesn't that sound complicated? Yes, cause it is! In Back, you can just put `if` statements into a `switch` statement and also break in them like so:

```java
switch element {
    break case value: print("its the value");
    break if myFunction(element): print("my function likes it :D");
    default: print("its not the value :c");
}
```

Ok, but we got even more to show you. For example, you can check **two values** in one `case` by just typing:

```java
switch element {
    break case value: print("its the value");
    break if myFunction(element): print("my function likes it :D");
    break case value1 || value2: print("its one of those values");
    default: print("its not the value :c");
}
```

# Functions

# Structs

## Implementations