# expression-evaluator

A simple expression evaluator that tokenizes an input string, converts it to postfix notation using the shunting-yard algorithm, and evaluates the postfix expression.

Originally written as a school project with constraints (no standard library; lexer/parser/evaluator implemented as classes; `Queue`/`Stack` implemented via private inheritance from a supplied linked list class). I rewrote it into a C++20 project built with Meson, only keeping the custom linked list class requirement.

## Example usage

![Example usage](gh-assets/example-usage.png)

## Original Group Members

- Felipe Horacio Mateu
- Miguel Rybaltowski Marion

## Supported syntax

- Number literals: integers and floats (`12`, `3.14`, `.5`)
- Boolean literals: `true`, `false`
- Parentheses: `(`, `)`
- Operators:
    - Arithmetic: `+`, `-`, `*`, `/`, `^`
    - Comparison: `==`, `!=`, `>`, `<`, `>=`, `<=`
    - Logical: `&&`, `||`
    - Unary minus: `-` (when used in operand position)

Strict type rules:

- Arithmetic/comparison operators require numbers
- Logical operators require booleans
- Equality/inequality require both operands to be of the same type (numeric or boolean)

## Build

```sh
meson setup build
meson compile -C build
```

## Run

```sh
ninja -C build run
```

Or directly after building:

```sh
./build/expression-evaluator
```

## Tests

```sh
meson test -C build --print-errorlogs
```
