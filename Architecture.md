# Architecture

## Frontend

All users of the library access its functionality through the opaque `re` struct. This struct has one member, a pointer to an `re_data` struct. This is not defined in the public API.

This method requires an extra memory allocation for each regex, but greatly simplifies ABI compatibility later down the line.

## Compiler Overview

```mermaid
graph TD
  A[const char* regex] -->|"Parser (re_parse.c)"| B["AST (re_ast.c)"]
  B -->|"Compiler (re_compile.c)"| C["Bytecode (re_prog.c)"]
  B -->|"Class Compiler (re_compile_charclass.c)"| C
```
