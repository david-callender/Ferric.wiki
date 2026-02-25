Welcome to the Ferric wiki!


You can understand our project as split into 3 components:

```mermaid
flowchart TD
  in@{ shape: sl-rect, label: "File Input" }
  lexer@{ shape: tri, label: "Lexer" }
  parser@{ shape: trap-t, label: "Parser" }
  interpreter@{ shape rect, label: "Interpreter" }
  out((Out))

  in-->|Text|lexer

  subgraph Parts Of Our Program
    lexer-->|Tokens|parser
    parser-->|Abstract Syntax Tree|interpreter
  end

  interpreter-->out
```