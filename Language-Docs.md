# Getting Started

!STOP! This _is_ the scenic route route through ferric, if you'd prefer a more succint, API-like summarization visit this page.

Ferric is fairly bog-standard, c-like scripting language. We're not trying to reinvent the wheel here; syntax design decisions were made fairly conservatively, with a few changes that are outlined below.

## Variables
Pretty much what you'd expect.
```rust
let a = 5;
let b = 10;
let c = a + b;
```
We even support string literals!
```rust
let my_name = "Riley";
```
## Conditionals
Notably, this is the first divergence from a typical programming language; that is, every conditional ends with a semicolon (`;`). And not just that, but _every_ block of code ends with a semicolon. This provides two benefits: (1) parsing  is easier and more explicit, and (2) it guarantees that all blocks of ferric code evaluate to an something that can be used as a value.

Anyways, onto the code:

```rust
// in something.fe...

let i = 5;

if i > 5 {
    print("Hello");
} otherwise if i < 5 {
    print("Hi");
} otherwise {
    print("This is equal");
};
```

## Loops
As of 4/4/26, for loops are <u>not</u> supported, but while loops should be able to get everything you need done (don't worry, they will be added in the near future—we're not cavemen).

```rust

let my_dog = "Janet";
let i = 0;

while i < 6 {
    print(substr(my_dog,0,6));
    i = i + 1;
};

```

## Standard Libary Functions

As I'm sure you've seen already, there are already a few standard libary functions within ferric. Nothing fancy, just enough for simple operations.

`substr(s: String, begin: number, end: number)` - takes a substring of given string

`clock()` - returns the time since the interpreter has started

`print()` - prints a variable, mathematical expression, string, etc.

...and many more! I would visit the complete documentation if you're curious.
