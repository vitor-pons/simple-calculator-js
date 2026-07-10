# Simple Calculator (JS)

A small JavaScript calculator built as a learning exercise, focused on practicing constructor functions, object method lookup, and basic input validation.

## What it does

Takes a string like `"3 + 5"` and returns the result. Supports addition and subtraction.

```javascript
let calc = new Calculator();
calc.calculate('3 + 5'); // 8
calc.calculate('10 - 4'); // 6
```

## Concepts practiced

- Constructor functions and `this`
- Storing operations in an object and looking them up dynamically instead of using if/else chains
- Arrow functions
- Basic input validation with `isNaN`

## Status

Learning project — built while studying JavaScript fundamentals. More operations (multiplication, division) may be added later.

## How to run

Open `calculator.js` in a browser console, or include it in an HTML file and call `calc.calculate(...)` — results are shown via `alert()`.
