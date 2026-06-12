# Calculator

A simple Python calculator with four basic arithmetic operations.

## Functions

- `add(a, b)` — returns the sum of a and b
- `subtract(a, b)` — returns a minus b
- `multiply(a, b)` — returns the product of a and b
- `divide(a, b)` — returns a divided by b; raises `ValueError` if b is zero

## Usage

```python
from calculator import add, subtract, multiply, divide

add(2, 3)        # 5
subtract(10, 4)  # 6
multiply(3, 7)   # 21
divide(10, 2)    # 5.0
```

## Running Tests

```bash
python -m pytest test_calculator.py
```
