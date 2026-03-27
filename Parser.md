## Overview

The parser is responsible for taking a iterator of tokens and producing the root of an abstract syntax tree (AST). This tree is then used by the interpreter to execute each part of the program in the correct order. Each node in the tree can either have other nodes as children (such as the `Expr::Binary` node, or it can have no children, such as the `Expr::Literal` node. The main challenge of parsing is determining the precedence of each node. Nodes that must be executed first are said to have higher precedence. You can think of this intuitively as nodes with higher precedence have a higher "binding power". For example, `4 + 5 * 6` could be parsed (correctly) as
```mermaid
flowchart TD
    A["Expr::Operation(Add)"] --> B["Expr::Literal(4)"]
    A --> C["Expr::Operation(Multiply)"]
    C --> D["Expr::Literal(5)"]
    C --> E["Expr::Literal(6)"]
```
or (incorrectly) as
```mermaid
flowchart TD
    A["Expr::Operation(Multiply)"] --> B["Expr::Operation(Add)"]
    B --> D["Expr::Literal(4)"]
    B --> E["Expr::Literal(5)"]
    A --> C["Expr::Literal(6)"]
```

## Recursive Descent

In Ferric, this is implemented as a recursive descent parser. This type of parser solves the precedence issue by having distinct functions that can parse its node or **any other node of higher precedence**. We can decide the precedence of nodes through the order of these "rungs" of the parser. For example, if we wanted to parse addition and multiplications, our parser would look something like this:
```
fn parse() {
    parse_add();
}

fn parse_add() {
    left = parse_mul();
    if can parse addition {
        right = parse_mul();
        return addition_node(left, right);
    }
}

fn parse_mul() {
    left = parse_num();
    if can parse multiplication {
        right = parse_num();
        return multiplication_node(left, right);
    }
}
```

Notice that at each step, the left and right sides of the operation can only parse nodes of higher precedence (they need to be executed first). So, when we have finished parsing the left side, we have parsed everything to the left of the operator that can be executed before the operator. Then, if the operator is present, we continue to parse everything on the right side that must be executed before the operator. This ensures that the tree is generated in the correct order.

## Parse Order

This is the order that expressions are parsed. Each function should only call the next function in the list, or `parse_expr()` to start a new recursion and parse a full inner expression. This should be kept up to date with `src/parser.rs`
1. `parse_expr()` - The top level parsing function. Parses a full expression.
2. `parse_keywords()` - Parses expressions starting with keywords, such as if expressions and variable declarations and everything lower.
3. `parse_comparisons()` - Parses comparison operators such as `==` and `>` and everything lower.
4. `parse_add_subtract()` - Parses addition expressions and everything lower.
5. `parse_multiply_divide()` - Parses multiplication expressions and everything lower.
6. `parse_unary_op()` - Parses unary operations such as `!` or `~` and everything lower.
6. `parse_basic()` - Parses things that have the highest precedence, such as parentheses and literals.

## List of Expressions

This list should be kept up to date with `src/parser.rs`
| Name | Description |
| --- | --- |
| Literal | Represents a literal value |
| Ident | Represents an identifier |
| Binary | Represents a binary operation with a given operator. |
| Unary  | Represents a unary operation with a given operator. |
| Call | Represents a function call. |
| Decl | Represents a variable declaration with the `let` keyword. |
| VarGet | Represents a variable access. |
| Block | Represents a block as a list of expressions. |
| If | Represents an `if` block. |