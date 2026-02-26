## Overview

The parser is responsible for taking a iterator of tokens and producing the root of an abstract syntax tree (AST). This tree is then used by the interpreter to determine the correct order to execute parts the program. Each node in the tree can either have other nodes as children (such as the `Expr::Operation` node, or it can have no children, such as the `Expr::Literal` node. The main challenge of parsing is determining the precedence of each node. Nodes that must be executed first are said to have higher precedence. For example, `4 + 5 * 6` could be parsed (correctly) as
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

In Ferric, this is implemented as a recursive descent parser. This type of parser solves the precedence issue by having distinct functions that can parse its node or **any other node of higher precedence**. We can decide the precedence of operators through the order of these "rungs" of the parser. For example, if we wanted to parse addition and multiplications, our parser would look something like this:
```
fn parse() {
    parse_add();
}

fn parse_add() {
    left = parse_mul();
    if can parse addition {
        right = parse_mul();
        return addition node(left, right);
    }
}

fn parse_mul() {
    left = parse_basic();
    if can parse multiplication {
        right = parse_basic();
        return multiplication node(left, right);
    }
}
```

Notice that at each step, the left and right sides of the operation can only parse nodes of higher precedence (they need to be executed first). So, when we have finished parsing the left side, we have parsed everything to the left of the operator that can be executed before the operator. Then, if the operator is present, we continue to parse everything on the right side that must be executed before the operator. This ensures that the tree is generated in the correct order.

## Parse Order

This is the order that expressions are parsed. Each function should only call the next function in the list, or `parse()` to start a new recursion. This should be kept up to date with `src/parser.rs`
1. `parse()` - The top level parsing function. Parses a full expression.
2. `parse_add()` - Parses addition expressions and everything lower.
3. `parse_multiplication()` - Parses multiplication expressions and everything lower.
4. `parse_basic()` - Parses things that have the highest precedence, such as parentheses and literals.

## List of Expressions

This list should be kept up to date with `src/parser.rs`

| Name | Members | Description |
| --- | --- | --- |
| Literal | `(RuntimeVal)` | Represents a literal value |
| Operation | `left: Box<Expr>`, `operation: Operation`, `right: Box<Expr>` | Represents a binary operation with a given operator. `operator` can be `Add`, `Subtract`, `Multiply`, or Divide. |

