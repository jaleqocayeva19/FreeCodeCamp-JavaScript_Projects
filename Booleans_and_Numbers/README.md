# Debug Type Coercion Errors in JavaScript

This project is a JavaScript debugging exercise from freeCodeCamp. It focuses on identifying and fixing common type coercion bugs in basic arithmetic operations to ensure clean, predictable, and readable code.

## 📌 Project Overview

In JavaScript, unexpected type coercion occurs when operating on mixed data types (such as strings, booleans, or `null`). The main goal of this lab is to clean up buggy calculations by replacing improper types with proper numeric values.

## 🎯 User Stories & Fixes

- **`firstResult`**: Correctly adds `5` and `10` to get `15`.
- **`secondResult`**: Correctly subtracts `5` from `8` to get `3`.
- **`thirdResult`**: Produces `6` by adding two numbers (replaces boolean value with a number).
- **`fourthResult`**: Produces `8` by adding two numbers (replaces boolean value with a number).
- **`fifthResult`**: Correctly multiplies two numbers to get `20` (replaces string value with a number).
- **`sixthResult`**: Correctly adds two numbers to produce `22` (replaces `null` with a number).

## 🛠️ Corrected JavaScript Code

```javascript
const firstResult = 5 + 10;
const secondResult = 8 - 5;
const thirdResult = 5 + 1; // Replaced boolean with 1
const fourthResult = 7 + 1; // Replaced boolean with 1
const fifthResult = 10 * 2; // Replaced "10" with 10
const sixthResult = 22 + 0; // Replaced null with 0 (or appropriate number)
