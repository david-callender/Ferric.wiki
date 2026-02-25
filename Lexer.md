## Overview

The job of the lexer is to take a stream of bytes and figure out which bytes should be grouped together into a larger unit called a Token. For example, the bytes `b'f'`, `b'o'`, and `b'r'` make up the `for` keyword, and should be grouped together. There are 3 types of tokens: one byte tokens, multi-byte tokens, and literal tokens.

## List of Tokens

This list should be kept up to date with `src/lexer.rs`
| Internal Representation | Source Code Representation | Type        |
| ----------------------- | -------------------------- | ----------- |
| `Let`                   | `let`                      | Multi-byte  |
| `If`                    | `if`                       | Multi-byte  |
| `Elseif`                | `elseif`                   | Multi-byte  |
| `Otherwise`             | `otherwise`                | Multi-byte  |
| `While`                 | `while`                    | Multi-byte  |
| `Fn`                    | `fn`                       | Multi-byte  |
| `OpenParen`             | `(`                        | Single-byte |
| `CloseParen`            | `)`                        | Single-byte |
| `OpenBracket`           | `{`                        | Single-byte |
| `CloseBracket`          | `}`                        | Single-byte |
| `Semi`                  | `;`                        | Single-byte |
| `Comma`                 | `,`                        | Single-byte |
| `Eq`                    | `=`                        | Single-byte |
| `EqEq`                  | `==`                       | Multi-byte  |
| `BangEq`                | `!=`                       | Multi-byte  |
| `Plus`                  | `+`                        | Single-byte |
| `Minus`                 | `-`                        | Single-byte |
| `Star`                  | `*`                        | Single-byte |
| `Slash`                 | `/`                        | Single-byte |
| `Greater`               | `>`                        | Single-byte |
| `GreaterEq`             | `>=`                       | Multi-byte  |
| `Less`                  | `<`                        | Single-byte |
| `LessEq`                | `<=`                       | Multi-byte  |
| `LAnd`                  | `and`                      | Multi-byte  |
| `LOr`                   | `or`                       | Multi-byte  |
| `Bang`                  | `!`                        | Single-byte |
| `StringLit(String)`     | matches `/".*"/`           | Literal     |
| `NumLit(f64)`           | matches `/\d+(.\d+)?/`     | Literal     |
| `Ident(String)`         | matches `/[A-Za-z_]\w*/`   | Literal     |

### Literal Tokens

These tokens are defined using a regex. `StringLit` must be any non-newline characters surrounded by double quotes. `NumLit` must be 1 or more digits optionally followed by a dot and 1 or more digits. `Ident` must be an alphabetic character or `_` followed by 0 or more alphanumeric characters or `_`.

## Edge Cases

* `""` is a valid string literal and should not panic.
* Number literals cannot start or end with a period, so `1.` and `.1` are not valid number literals and should panic with an appropriate error message.
* Identifiers cannot be any of the reserved keywords.
* Identifiers cannot start with a number to avoid confusing them for number literals. The input bytes `"4hello"` should be parsed as `[Token::NumLit(4.0), Token::Ident("hello".to_string())]`.


