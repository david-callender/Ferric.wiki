## Interpreter Architecture

The interpreter takes the ast generated in `parser.rs` and yields a single
`RuntimeVal` - be that a number, string, etc.

```mermaid
flowchart TD
  parser@{ shape: manual-input, label: "Parsed AST"}
  evaluate@{ shape: circle, label: "evaluate()" }
  expr@{ shape: text, label: "Expr" }
  runtimeVal@{shape: text, label: "RuntimeVal"}

  out@{ shape: rounded, label: "out" }
  parser -->evaluate

  subgraph Interpreter
  evaluate -->expr
  expr --> evaluate
  evaluate -->runtimeVal 
  end

  runtimeVal-->out

```

#### `RuntimeVal`
A single literal; could be a Number, String, etc. The essential building block
of the ast, and the "output" of a program or result of a call to `evaluate()` on
an `Expr`.

#### `evaluate()`
Takes a single head `Expr` and recursively evaluates its children until a single
`RuntimeVal` is reached. 

```mermaid
flowchart TD
  Add{Add}
  Subtract{Subtract}
  ...@{ shape : text, label: "Other\n operations\n w/ 2 arguments"}
  Other@{ shape : text, label: "Other\n Operations"}
  return("return")
  Expr@{ shape: sl-rect, label: "evaluate(Expr)" }

  BinaryOperation{"Binary Operation"}
  UnaryOperation{"Unary Operation"}
  Literal{Literal}
  BinaryEval("**recursively** evaluate(left_child), evaluate(right_child)")
  UnaryEval("**recursively** evaluate(right_child)")
  
  Expr-->Other & Literal & BinaryOperation & UnaryOperation

  BinaryOperation-->BinaryEval
  UnaryOperation-->UnaryEval

  BinaryEval-->Add & Subtract & ...
  Add & Subtract & ... & Literal & UnaryEval --> return
```

#### `interpret()`
Handles the result of `evaluate()` function.
