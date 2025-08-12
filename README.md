# Simple Tree Walking Interpreter

A simple, educational tree walking interpreter written in Python that demonstrates the fundamental concepts of programming language implementation. This project implements a basic interpreter that can evaluate mathematical expressions and print statements.

## 🚀 Features

- **Lexical Analysis**: Tokenizes source code into meaningful tokens
- **Abstract Syntax Tree (AST)**: Builds a tree representation of the code structure
- **Parser**: Converts tokens into an AST with proper operator precedence
- **Tree Walking Interpreter**: Executes code by traversing the AST
- **Support for**:
  - Integer arithmetic operations (+, -, *, /)
  - Parentheses for grouping expressions
  - Print statements
  - Operator precedence handling

## 🏗️ Architecture

The interpreter follows a classic three-phase architecture:

1. **Lexer** → **Parser** → **Interpreter**
2. **Source Code** → **Tokens** → **AST** → **Execution**

### Components

- **`Lexer`**: Breaks source code into tokens
- **`Parser`**: Constructs an Abstract Syntax Tree
- **`Interpreter`**: Walks the AST and executes operations
- **AST Nodes**: `NumberNode`, `BinaryOpNode`, `PrintNode`

## 📋 Requirements

- Python 3.13 or higher
- No external dependencies required

## 🚀 Installation & Usage

### Running the Interpreter

```bash
# Using uv (recommended)
uv run interpreter.py

# Or with Python directly
python interpreter.py
```

### Using as a Module

```python
from interpreter import interpret

# Evaluate a simple expression
interpret("print(2 + 3 * 4)")

# Evaluate with parentheses
interpret("print((2 + 3) * 4)")
```

## 💡 Examples

### Example 1: Basic Arithmetic
```python
print(2 + 3 * 4)
```
**Output**: `14` (demonstrates operator precedence)

### Example 2: Parentheses Grouping
```python
print((2 + 3) * 4)
```
**Output**: `20` (parentheses override precedence)

### Example 3: Complex Expression
```python
print(10 - 2 * 3)
```
**Output**: `4` (multiplication before subtraction)

### Example 4: Division and Addition
```python
print(100 / 5 + 3)
```
**Output**: `23` (division before addition)

## 🔍 How It Works

### 1. Lexical Analysis
The lexer scans the source code character by character, identifying:
- Numbers (integers)
- Operators (+, -, *, /)
- Parentheses
- Keywords (print)
- Whitespace (ignored)

### 2. Parsing
The parser builds an AST respecting operator precedence:
- **Highest**: Parentheses `()`
- **High**: Multiplication `*` and Division `/`
- **Low**: Addition `+` and Subtraction `-`

### 3. Interpretation
The tree walking interpreter:
- Visits each node in the AST
- Evaluates expressions recursively
- Applies operations in the correct order
- Produces the final result

## 🧪 Testing

The project includes built-in test examples that demonstrate various scenarios:

- Basic arithmetic operations
- Operator precedence
- Parentheses grouping
- Complex expressions

Run the examples with:
```bash
uv run interpreter.py
```

## 📚 Educational Value

This project is excellent for learning:
- **Compiler Design**: Understanding the phases of language processing
- **Data Structures**: Working with trees and recursive algorithms
- **Parsing**: Implementing recursive descent parsing
- **Interpreter Design**: Tree walking execution models
- **Python**: Advanced Python features like enums, dataclasses, and reflection

## 🔧 Project Structure

```
simple-tree-walking-interpreter/
├── interpreter.py      # Main interpreter implementation
├── pyproject.toml     # Project configuration
└── README.md          # This file
```

## 🚧 Limitations

- Only supports integer arithmetic (no floating point)
- Limited to basic mathematical operations
- No variables or assignment statements
- No control flow (if/else, loops)
- No function definitions
- No error recovery (fails on first syntax error)

## 🎯 Future Enhancements

Potential improvements could include:
- Floating point support
- Variable declarations and assignment
- Control flow statements
- Function definitions
- Better error handling and recovery
- More operators (modulo, power, etc.)
- String literals and concatenation

## 🤝 Contributing

This is an educational project, but contributions are welcome! Feel free to:
- Report bugs
- Suggest improvements
- Add new features
- Improve documentation

## 📄 License

This project is open source and available under the MIT License.

## 🎓 Learning Resources

If you're interested in learning more about interpreters and compilers:
- "Crafting Interpreters" by Robert Nystrom
- "Compilers: Principles, Techniques, and Tools" (Dragon Book)
- "Modern Compiler Implementation" by Andrew Appel

---

**Happy Interpreting! 🚀**
