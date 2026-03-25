## Boolean Algebra Calculator

A Java command-line tool that evaluates boolean algebra expressions and generates their complete truth tables.

### What It Does

The user enters a boolean equation (e.g., `A.B+C`) and the number of variables, and the program outputs the result column of the truth table — one value per input combination.

### How It Works

The project is composed of three classes:

1. **`StringParser`** — Converts the infix boolean expression to prefix (Polish) notation using a stack-based shunting-yard algorithm. Handles parentheses and operator precedence.

2. **`Logics`** — Generates the full truth table for `n` variables (2ⁿ rows), then evaluates the prefix expression using a stack, column by column, applying the appropriate boolean operation at each step.

3. **`Calculator`** — Entry point. Reads user input, wires `StringParser` and `Logics` together, and prints the result.

### Supported Operators

| Symbol | Operation |
|--------|-----------|
| `.`    | AND       |
| `+`    | OR        |
| `^`    | XOR       |
| `!`    | NOT       |

### Input Requirements

- Expression must be in **Sum of Products (SOP)** form for best results.
- Variables must be **adjacent capital letters** (e.g., `A`, `B`, `C`...).
- No spaces in the expression.
- More than 5 variables may cause memory overflow due to 2ⁿ table size.

### Running the Project

```bash
git clone https://github.com/Shrivastava-Aditya/Boolean-Algebra-Calculator
cd src
javac Calculator.java
java Calculator
```

### Tools

- Java 11
- IntelliJ IDEA

### Known Limitations

- Complex nested equations with multiple simultaneous operators may not parse correctly.
- NOT (`!`) operates on only one operand but the current prefix evaluator always pops two — edge cases may produce unexpected results.
- Operator precedence handling has minor inconsistencies in some expressions.

#### Forks and contributions are highly appreciated. 🤍
