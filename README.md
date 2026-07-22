# Expression Evaluator (Calculator Engine)

A console-based C++ application that evaluates mathematical expressions
involving `+`, `-`, `*`, `/`, and parentheses, following standard operator
precedence.

Example: `(12 + 5) * 3 - 10 / 2` → `46`

## Features
- Handles `+ - * /` with correct precedence and left-to-right associativity
- Supports nested parentheses
- Validates input before processing (rejects malformed expressions)
- Detects and reports errors: unmatched parentheses, invalid characters,
  division by zero, malformed operator sequences

## Architecture

The evaluator works as a pipeline:

```
User Input → Validator → Tokenizer → Infix-to-Postfix Converter → Postfix Evaluator → Result
```

Each stage is a separate module with a single responsibility:

| Module      | Responsibility                                      |
|-------------|------------------------------------------------------|
| `validator` | Checks the raw expression string for errors before any processing |
| `tokenizer` | Splits a valid expression string into tokens (numbers, operators, parentheses) |
| `converter` | Converts infix tokens to postfix using the Shunting Yard algorithm |
| `evaluator` | Evaluates a postfix expression using a stack |
| `utils`     | Shared helpers: `isOperator`, `isParenthesis`, `precedence`, `applyOp` |
| `main`      | Coordinates the pipeline and handles I/O — contains no business logic |

## Project Structure
```
Expression-Evaluator/
├── include/        # Header files (interfaces)
│   ├── tokenizer.h
│   ├── validator.h
│   ├── converter.h
│   ├── evaluator.h
│   └── utils.h
├── src/            # Implementation files
│   ├── main.cpp
│   ├── tokenizer.cpp
│   ├── validator.cpp
│   ├── converter.cpp
│   ├── evaluator.cpp
│   └── utils.cpp
├── test/
│   └── testcases.txt
├── README.md
└── .gitignore
```

## Build & Run
```bash
g++ -std=c++17 -Iinclude src/*.cpp -o calculator
./calculator
```

## Usage
```
Expression Evaluator (type 'exit' to quit)

> (12 + 5) * 3 - 10 / 2
= 46

> exit
```

## Known Limitations
- Integer arithmetic only (no decimal support) — `5 / 2` evaluates to `2`
- No support for unary minus (e.g. `-5 + 3` is not handled)
- No support for exponentiation

## Possible Future Improvements
- Add `double` support for decimal results
- Add unary operator handling
- Add `^` (power) operator
- Support variables (e.g. `x = 5`)
