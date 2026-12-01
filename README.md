# SimpleLang Mini Compiler & Interactive Web IDE

A Python-based educational compiler that translates programs written in **SimpleLang** through a complete compilation pipeline:

**Source Code → Lexical Analysis → Parsing → Semantic Analysis → Intermediate Code → Optimization → Assembly Generation**

This project demonstrates core compiler engineering concepts, including language processing, parsing, intermediate representations, optimization techniques, and code generation.

---

## Overview

The SimpleLang Mini Compiler is a custom compiler implemented from scratch in Python. It includes:

- A handwritten lexical analyzer
- A recursive descent parser
- Abstract Syntax Tree (AST) generation
- Symbol table management
- Semantic analysis
- Three-Address Code (TAC) generation
- Multi-pass optimization
- Register-based target code generation
- An interactive Web IDE for visualizing compiler stages

The goal is to show how high-level source code is transformed into lower-level representations through the major phases of a compiler.

---

## Features

### Lexical Analysis
- Converts source code into structured tokens
- Detects keywords, identifiers, operators, constants, and comments
- Reports errors with line and column numbers

### Syntax Analysis
- Handwritten recursive descent parser that generates an Abstract Syntax Tree (AST)
- Supports variable declarations, assignments, conditional statements, loops, and nested blocks

### Semantic Analysis
Compile-time validation:
- Variable declaration checking
- Scope resolution
- Type compatibility checking
- Invalid operation detection

### Intermediate Code Generation
Generates Three-Address Code (TAC).

Source:
```
c = a + b;
```

Generated TAC:
```
t1 = a + b
c = t1
```

### Code Optimization
Five optimization techniques are applied:
- Constant folding
- Constant propagation
- Algebraic simplification
- Copy propagation
- Dead code elimination

Example:

Before:
```
x = 10 + 5
```

After:
```
x = 15
```

### Target Code Generation
Generates register-based, assembly-style instructions (`MOV`, `ADD`, `CMP`, `JE`, and others). Virtual registers manage intermediate computations.

### Interactive Web IDE
A browser-based IDE for visualizing each compiler phase. It lets you:
- Write SimpleLang programs
- Compile source code
- View generated tokens
- Explore AST structures
- Inspect symbol tables
- Review semantic analysis results
- Compare optimized TAC output
- View generated assembly instructions

---

## Compiler Architecture

```
        SimpleLang Source Code
                  |
                  v
          Lexical Analysis
                  |
                  v
           Syntax Analysis
                  |
                  v
          Semantic Analysis
                  |
                  v
        Three-Address Code (TAC)
                  |
                  v
          Code Optimization
                  |
                  v
       Target Code Generation
                  |
                  v
           Assembly Output
```

---

## Tech Stack

| Area | Tools |
|---|---|
| Languages | Python, HTML, CSS, JavaScript |
| Compiler concepts | Recursive descent parsing, abstract syntax trees, symbol tables, intermediate representation, optimization algorithms, register allocation |

---

## Project Structure

```
mini-compiler/
├── compiler/
│   ├── lexer.py
│   ├── parser.py
│   ├── symbol_table.py
│   ├── semantic_analyzer.py
│   ├── tac_generator.py
│   ├── optimizer.py
│   └── codegen.py
├── web/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── samples/
│   ├── valid_program.txt
│   ├── syntax_error.txt
│   └── semantic_error.txt
├── docs/
│   └── user_manual.md
├── main.py
├── server.py
├── test_compiler.py
└── README.md
```

---

## Getting Started

**Requirements:** Python 3.8 or higher. No external dependencies.

1. **Clone the repository**
   ```bash
   git clone https://github.com/amalcaziiz/Compiler.git
   cd Compiler
   ```

2. **Run the Web IDE**
   ```bash
   python server.py
   ```
   Then open http://localhost:8000

3. **Or run the CLI compiler**
   ```bash
   python main.py samples/valid_program.txt
   ```

## Testing

Automated tests cover the lexer, parser, symbol table, semantic validation, TAC generation, optimization passes, and code generation.

```bash
python test_compiler.py
```

---

## Documentation

Detailed technical documentation is in [`docs/user_manual.md`](docs/user_manual.md), including the language grammar, compiler architecture, compilation phases, optimization details, and implementation explanations.

---

## Project Purpose

This project demonstrates the fundamentals of compiler construction by implementing a complete pipeline from source code to generated output. It was developed to explore programming language design, compiler architecture, and software engineering principles.

---

## Author

**Amal Bashir Abdi**
GitHub: [@amalcaziiz](https://github.com/amalcaziiz)
