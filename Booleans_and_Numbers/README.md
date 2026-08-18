# JavaScript Fundamentals: Debugging Lab Exercises

This repository contains solutions for two JavaScript debugging lab exercises from freeCodeCamp, focusing on type coercion and increment/decrement operators.

---

## 🛠️ Lab 1: Debug Type Coercion Errors

Fixing unexpected type coercion bugs in arithmetic operations by replacing mixed data types (strings, booleans, `null`) with proper numeric values.

### Requirements & Solutions

- **`firstResult`**: Adds `5` and `10` to get `15`.
- **`secondResult`**: Subtracts `5` from `8` to get `3`.
- **`thirdResult`**: Produces `6` by replacing a boolean with a number.
- **`fourthResult`**: Produces `8` by replacing a boolean with a number.
- **`fifthResult`**: Produces `20` by replacing a string multiplication with numbers.
- **`sixthResult`**: Produces `22` by replacing `null` with a number.

```javascript
const firstResult = 5 + 10;
const secondResult = 8 - 5;
const thirdResult = 5 + 1;
const fourthResult = 7 + 1;
const fifthResult = 10 * 2;
const sixthResult = 22 + 0;
