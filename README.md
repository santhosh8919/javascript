# JavaScript Complete Course - Interview Preparation Guide

## Table of Contents

1. [Data Types](#data-types)
2. [Variables and Operators](#variables-and-operators)
3. [Control Statements](#control-statements)
4. [Functions](#functions)
5. [Arrays](#arrays)
6. [Strings](#strings)
7. [Date and Time](#date-and-time)
8. [Math Object](#math-object)
9. [ES6+ Features](#es6-features)
10. [Advanced JavaScript](#advanced-javascript)
11. [DOM and BOM](#dom-and-bom)
12. [Events](#events)
13. [Object-Oriented JavaScript](#object-oriented-javascript)
14. [Asynchronous JavaScript](#asynchronous-javascript)
15. [JSON Methods](#json-methods)
16. [AJAX and XMLHttpRequest](#ajax-and-xmlhttprequest)
17. [Timing Functions](#timing-functions)
18. [Special Operators](#special-operators)

---

## Data Types

### Primitive Data Types

#### 1. Number

- Represents numeric values (integers and floating-point)

```javascript
var myFavNum = -5;
console.log(myFavNum);
```

#### 2. String

- Sequence of characters in quotes

```javascript
var myName = "vinod";
console.log(myName);
```

#### 3. Boolean

- Logical entity: `true` or `false`

```javascript
var isRaining = false;
var areYouAwesome = true;
```

#### 4. Undefined

- Absence of value or uninitialized variable

```javascript
var vinod;
console.log(vinod); // undefined
```

#### 5. Null

- Explicit absence of value

```javascript
var badMemories = null;
console.log(badMemories);
```

#### 6. BigInt

- Large integers (ES2020)

```javascript
const bigNumber = 1234567890123456789012345678901234567890n;
```

#### 7. Symbol

- Unique and immutable identifiers

```javascript
const mySymbol = Symbol("description");
```

### Important Interview Questions

#### Q1: Difference between `null` and `undefined`

- **null**: Intentionally empty box (explicit absence)
- **undefined**: Box that wasn't opened yet (uninitialized)

#### Q2: Purpose of `typeof` operator

```javascript
var myName = 1;
console.log(typeof myName); // "number"
```

#### Q3: Result of `typeof null`

```javascript
console.log(typeof null); // "object" (JavaScript bug)
```

#### Q4: Convert string to number

```javascript
var myFavNum = "10";
console.log(typeof +myFavNum); // "number"
console.log(typeof Number(myFavNum)); // "number"
```

#### Q5: Convert number to string

```javascript
var str = 5;
console.log(typeof (str + "")); // "string"
```

#### Q6: Type Coercion with Operators

**JavaScript performs automatic type conversion (coercion) based on the operator used:**

**Case 1: Subtraction (-) Forces Numeric Conversion**

```javascript
let sum = "5" - 5;
console.log(sum); // 0
```

- `"5"` is a string, but the `-` operator **forces numeric conversion**
- `"5"` → `5` (number)
- `5 - 5` → `0`
- Result: **`0`** (number)

**Case 2: Addition (+) Performs String Concatenation**

```javascript
let sum = "10" + 5;
console.log(sum); // "105"
```

- `"10"` is a string, and the `+` operator **performs string concatenation** if one operand is a string
- `"10"` + `5` → `"105"`
- Result: **`"105"`** (string)

**Key Points:**

- **Subtraction (`-`)**: Always converts to numbers
- **Addition (`+`)**: Concatenates if any operand is a string
- **Multiplication (`*`)** and **Division (`/`)**: Always convert to numbers

**More Examples:**

```javascript
console.log("5" * 2); // 10 (number)
console.log("10" / 2); // 5 (number)
console.log("5" + 2); // "52" (string)
console.log(5 + "2"); // "52" (string)
console.log("5" - "2"); // 3 (number)
```

**Chain Addition with Strings:**

```javascript
console.log("40" + 10 + 10); // "401010"
```

**Step-by-step evaluation:**

1. `"40" + 10` → `"4010"` (string concatenation)
2. `"4010" + 10` → `"401010"` (string concatenation)

**Key Point:** Addition (`+`) is **left-associative** and performs string concatenation when ANY operand is a string.

**Compare with parentheses:**

```javascript
console.log("40" + (10 + 10)); // "4020"
```

- `(10 + 10)` → `20` (numeric addition first)
- `"40" + 20` → `"4020"` (then string concatenation)

#### Q7: Boolean Operations and Type Coercion

**Boolean to Number Conversion:**

- `true` → `1`
- `false` → `0`

**Boolean Arithmetic Examples:**

```javascript
console.log(true - true); // 1 - 1 = 0
console.log(true - false); // 1 - 0 = 1
console.log(false - true); // 0 - 1 = -1
console.log(false - false); // 0 - 0 = 0
```

**Mixing Strings and Booleans:**

**1. Using `-` (Subtraction) - Always Numeric Conversion:**

```javascript
let sum1 = "5" - true;
console.log(sum1); // 4
```

- `"5"` → **5** (number)
- `true` → **1** (number)
- `5 - 1` → **4**

```javascript
let sum2 = "5" - false;
console.log(sum2); // 5
```

- `"5"` → **5** (number)
- `false` → **0** (number)
- `5 - 0` → **5**

**2. Using `+` (Addition) - String Concatenation if Any Operand is String:**

```javascript
let sum3 = "5" + true;
console.log(sum3); // "5true"
```

- `"5"` + `true` → `"5true"` (string concatenation)

```javascript
let sum4 = "5" + false;
console.log(sum4); // "5false"
```

- `"5"` + `false` → `"5false"` (string concatenation)

**Quick Reference Table:**

| Expression     | Result     | Type   | Explanation                            |
| -------------- | ---------- | ------ | -------------------------------------- |
| `"5" - true`   | `4`        | number | Numeric conversion: "5" → 5, true → 1  |
| `"5" - false`  | `5`        | number | Numeric conversion: "5" → 5, false → 0 |
| `"5" + true`   | `"5true"`  | string | String concatenation                   |
| `"5" + false`  | `"5false"` | string | String concatenation                   |
| `true + true`  | `2`        | number | Both booleans: 1 + 1 = 2               |
| `true + false` | `1`        | number | Both booleans: 1 + 0 = 1               |

#### Q7.1: Explicit Type Conversion Functions

**JavaScript's Built-in Conversion Functions:**

Similar to Python's `bool()` and `int()` functions, JavaScript provides explicit conversion methods:

**Boolean Conversion:**

```javascript
// Boolean() function - converts to boolean
console.log(Boolean(0)); // false
console.log(Boolean(1)); // true
console.log(Boolean("")); // false
console.log(Boolean("hi")); // true
console.log(Boolean(null)); // false
console.log(Boolean([])); // true (empty array is truthy!)
```

**Number Conversion:**

```javascript
// Number() function - converts to number
console.log(Number(true)); // 1
console.log(Number(false)); // 0
console.log(Number("123")); // 123
console.log(Number("abc")); // NaN
console.log(Number("")); // 0 (empty string → 0)
console.log(Number(" ")); // 0 (whitespace → 0)
```

**String Conversion:**

```javascript
// String() function - converts to string
console.log(String(true)); // "true"
console.log(String(false)); // "false"
console.log(String(123)); // "123"
console.log(String(null)); // "null"
console.log(String(undefined)); // "undefined"
```

**Quick Conversion Tricks:**

```javascript
// Quick boolean conversion with !!
console.log(!!0); // false
console.log(!!1); // true
console.log(!!"hello"); // true

// Quick number conversion with +
console.log(+true); // 1
console.log(+false); // 0
console.log(+"123"); // 123

// Quick string conversion with +""
console.log(123 + ""); // "123"
console.log(true + ""); // "true"
```

**Comparison with Python-like syntax:**

```javascript
// Python: bool(0) → False  |  JavaScript: Boolean(0) → false
// Python: bool(1) → True   |  JavaScript: Boolean(1) → true
// Python: int(True) → 1    |  JavaScript: Number(true) → 1
// Python: int(False) → 0   |  JavaScript: Number(false) → 0
```

#### Q8: Operations Resulting in NaN (Not-a-Number)

**When JavaScript Cannot Convert Strings to Numbers:**

JavaScript shows its _"Not a Number"_ behavior when string-to-number conversion fails during mathematical operations.

**Case 1: Invalid String Division**

```javascript
console.log("ded" / 4); // NaN
```

- `/` forces **numeric conversion** for both operands
- `"ded"` → tries to convert to number → **fails** → `NaN`
- `NaN / 4` → still `NaN`

**Case 2: Number Division by Invalid String**

```javascript
console.log(5 / "hello"); // NaN
```

- `"hello"` → numeric conversion → **fails** → `NaN`
- `5 / NaN` → `NaN`

**More NaN Examples:**

```javascript
console.log("abc" - 5); // NaN
console.log("xyz" * 2); // NaN
console.log("test" % 3); // NaN
console.log(Math.sqrt(-1)); // NaN
```

**💡 Key Points:**

- If JavaScript can't convert a string to a number for math operations (`-`, `*`, `/`, `%`), the result is `NaN`
- **Exception**: `+` operator performs string concatenation instead of conversion when a string is involved
- `NaN` is the only value in JavaScript that is not equal to itself: `NaN === NaN` returns `false`
- Use `isNaN()` or `Number.isNaN()` to check for NaN values

**Testing for NaN:**

```javascript
console.log(isNaN("hello")); // true
console.log(Number.isNaN(NaN)); // true
console.log(Number.isNaN("hello")); // false (more strict)
```

#### Q9: Floating-Point Precision Issues

**JavaScript's Decimal Math Problem:**

JavaScript uses binary floating-point representation, which can cause precision issues with decimal calculations.

**The Problem:**

```javascript
var n = 0.3 + 0.3;
console.log(n); // 0.6000000000000001 (not exactly 0.6!)
```

**More Examples:**

```javascript
console.log(0.1 + 0.2); // 0.30000000000000004
console.log(0.1 + 0.2 === 0.3); // false
console.log(0.3 - 0.1); // 0.19999999999999998
```

**Solutions:**

**1. Using `toFixed()` Method:**

```javascript
var n = 0.3 + 0.3;
console.log(n.toFixed(2)); // "0.60" (returns string)
console.log(parseFloat(n.toFixed(2))); // 0.6 (back to number)
```

**2. Using `Math.round()` with Multiplication:**

```javascript
var n = 0.1 + 0.2;
console.log(Math.round(n * 100) / 100); // 0.3
```

**3. Using `Number.EPSILON` for Comparison:**

```javascript
function isEqual(a, b) {
  return Math.abs(a - b) < Number.EPSILON;
}

console.log(isEqual(0.1 + 0.2, 0.3)); // true
```

**4. Using Libraries (recommended for complex math):**

```javascript
// Using decimal.js or similar libraries
// decimal(0.1).plus(0.2).toString(); // "0.3"
```

**💡 Key Points:**

- Never use `===` to compare floating-point results directly
- Always round or use tolerance-based comparison for decimals
- `toFixed()` returns a string, use `parseFloat()` to convert back to number
- For financial calculations, consider using specialized libraries

### Truthy and Falsy Values

#### Falsy Values (6 total):

- `false`
- `0`
- `""` (empty string)
- `null`
- `undefined`
- `NaN`

#### Truthy Values:

- Everything else (non-empty strings, non-zero numbers, arrays, objects)

### parseInt and parseFloat

```javascript
// parseInt - converts to integer
console.log(parseInt("42.5")); // 42
console.log(parseInt("123abc")); // 123

// parseFloat - converts to floating-point
console.log(parseFloat("42.5")); // 42.5
console.log(parseFloat("123.45abc")); // 123.45

// When conversion fails
console.log(parseInt("xyz")); // NaN
console.log(isNaN("vinod")); // true
```

#### Key Points about NaN:

- `NaN === NaN` returns `false`
- Use `isNaN()` to check for NaN

---

## Variables and Operators

### Variable Declarations

- `var`: Function-scoped, hoisted
- `let`: Block-scoped (ES6)
- `const`: Block-scoped, immutable (ES6)

### `var` vs `let` in Functions: Scope Differences

#### Function Scope vs Block Scope

**`var` - Function Scoped:**

```javascript
function outerFunction() {
  var outerVar = "I'm in outer function";

  function innerFunction() {
    var innerVar = "I'm in inner function";
    console.log(outerVar); // ✅ Accessible - function scope
    console.log(innerVar); // ✅ Accessible - same function
  }

  innerFunction();
  console.log(outerVar); // ✅ Accessible - same function
  // console.log(innerVar); // ❌ Error - not accessible outside inner function
}

outerFunction();
// console.log(outerVar); // ❌ Error - not accessible outside function
```

**`let` - Block Scoped:**

```javascript
function outerFunction() {
  let outerLet = "I'm in outer function";

  if (true) {
    let blockLet = "I'm in block";
    console.log(outerLet); // ✅ Accessible
    console.log(blockLet); // ✅ Accessible - same block
  }

  // console.log(blockLet); // ❌ Error - block scoped

  function innerFunction() {
    let innerLet = "I'm in inner function";
    console.log(outerLet); // ✅ Accessible - lexical scope
    console.log(innerLet); // ✅ Accessible - same function
  }

  innerFunction();
}
```

#### Hoisting Behavior Differences

**`var` Hoisting:**

```javascript
function demonstrateVarHoisting() {
  console.log(myVar); // undefined (not error - hoisted but not initialized)

  if (true) {
    var myVar = "I'm hoisted to function scope";
  }

  console.log(myVar); // "I'm hoisted to function scope"

  function innerFunction() {
    console.log(myVar); // ✅ Accessible due to function scope
    var myVar = "Redeclared in inner function";
    console.log(myVar); // "Redeclared in inner function"
  }

  innerFunction();
  console.log(myVar); // Still "I'm hoisted to function scope"
}
```

**`let` Hoisting (Temporal Dead Zone):**

```javascript
function demonstrateLetHoisting() {
  // console.log(myLet); // ❌ ReferenceError - Temporal Dead Zone

  if (true) {
    let myLet = "I'm block scoped";
    console.log(myLet); // ✅ "I'm block scoped"
  }

  // console.log(myLet); // ❌ ReferenceError - not accessible outside block

  function innerFunction() {
    // console.log(myLet); // ❌ ReferenceError - myLet doesn't exist here
    let myLet = "Different variable in inner function";
    console.log(myLet); // ✅ "Different variable in inner function"
  }

  innerFunction();
}
```

#### Practical Examples: Closures and Loops

**Problem with `var` in Loops:**

```javascript
function createFunctionsWithVar() {
  var functions = [];

  for (var i = 0; i < 3; i++) {
    functions.push(function () {
      console.log(i); // All will print 3 (final value of i)
    });
  }

  return functions;
}

const funcsVar = createFunctionsWithVar();
funcsVar[0](); // 3 (not 0!)
funcsVar[1](); // 3 (not 1!)
funcsVar[2](); // 3 (not 2!)
```

**Solution with `let`:**

```javascript
function createFunctionsWithLet() {
  var functions = [];

  for (let i = 0; i < 3; i++) {
    // let creates new scope for each iteration
    functions.push(function () {
      console.log(i); // Each captures its own i value
    });
  }

  return functions;
}

const funcsLet = createFunctionsWithLet();
funcsLet[0](); // 0 ✅
funcsLet[1](); // 1 ✅
funcsLet[2](); // 2 ✅
```

#### Nested Function Access Patterns

**Complex Nested Example:**

```javascript
function grandparent() {
  var grandparentVar = "I'm from grandparent";
  let grandparentLet = "I'm let from grandparent";

  function parent() {
    var parentVar = "I'm from parent";
    let parentLet = "I'm let from parent";

    console.log(grandparentVar); // ✅ Accessible
    console.log(grandparentLet); // ✅ Accessible

    function child() {
      var childVar = "I'm from child";
      let childLet = "I'm let from child";

      // Child can access all outer scopes
      console.log(grandparentVar); // ✅
      console.log(grandparentLet); // ✅
      console.log(parentVar); // ✅
      console.log(parentLet); // ✅
      console.log(childVar); // ✅
      console.log(childLet); // ✅
    }

    child();
    // console.log(childVar); // ❌ Not accessible
    // console.log(childLet); // ❌ Not accessible
  }

  parent();
  // console.log(parentVar); // ❌ Not accessible
  // console.log(parentLet); // ❌ Not accessible
}
```

**Key Takeaways:**

- **`var`**: Function-scoped, hoisted, can cause issues in loops
- **`let`**: Block-scoped, temporal dead zone, safer for modern JavaScript
- **Inner functions**: Can always access outer function variables (lexical scoping)
- **Outer functions**: Cannot access inner function variables
- **Closures**: Both `var` and `let` work with closures, but `let` behaves more predictably

### Operators

#### Arithmetic Operators

```javascript
console.log(5 + 3); // Addition
console.log(10 - 5); // Subtraction
console.log(20 / 5); // Division
console.log(5 * 6); // Multiplication
console.log(27 % 4); // Remainder/Modulo
console.log(3 ** 3); // Exponentiation (ES2016)
```

#### Comparison Operators

- `==` vs `===`: Equality vs Strict Equality

```javascript
var num1 = 5;
var num2 = "5";
console.log(num1 == num2); // true (type coercion)
console.log(num1 === num2); // false (strict comparison)
```

#### Chained Comparisons and Type Coercion

**What does `console.log(2 < 40 < 5)` output and why?**

```javascript
console.log(2 < 40 < 5); // true
```

**Step-by-step evaluation:**

1. `2 < 40` is evaluated first. This is `true`.
2. Now, the expression becomes `true < 5`.
3. In JavaScript, `true` is coerced to `1` when used in a numeric context.
4. So, `1 < 5` is evaluated, which is `true`.

**Output:**

```
true
```

**Key Point:**  
JavaScript does not support chained comparisons like Python. Each comparison is evaluated left-to-right, and the result of the first comparison is used in the next, with type coercion if necessary.

#### Logical Operators

- `&&` (AND)
- `||` (OR)
- `!` (NOT)

#### Assignment Operators

- `=`, `+=`, `-=`, `*=`, `/=`, `%=`

---

## Control Statements

### 1. If-Else Statements

```javascript
var weather = "sunny";
if (weather === "rain") {
  console.log("take a raincoat");
} else {
  console.log("No need to take a raincoat");
}
```

### 2. Ternary Operator

```javascript
var age = 18;
console.log(age >= 18 ? "you can vote" : "you can't vote");
```

### 3. Switch Statement

```javascript
var area = "circle";
var PI = 3.142,
  r = 3;

switch (area) {
  case "circle":
    console.log("Area: " + PI * r ** 2);
    break;
  case "triangle":
    console.log("Area: " + (l * b) / 2);
    break;
  default:
    console.log("Invalid shape");
}
```

### If-Else vs Switch: Comparison Table

| **Aspect**           | **If-Else**                             | **Switch**                                    |
| -------------------- | --------------------------------------- | --------------------------------------------- |
| **Use Case**         | Complex conditions and ranges           | Exact matches of a single value               |
| **Performance**      | Slower with many conditions             | Faster with multiple values to check          |
| **Flexibility**      | More flexible for complex scenarios     | Less flexible, limited to specific conditions |
| **Flow Control**     | No fall-through; moves to next else     | Can have fall-through if `break` is omitted   |
| **Default Handling** | Uses `else` for default condition       | Has `default` case for unmatched values       |
| **Condition Types**  | Any boolean expression                  | Only equality comparisons                     |
| **Code Readability** | Can become complex with many conditions | Cleaner for multiple discrete values          |

**When to Use If-Else:**

```javascript
// Complex conditions
if (age >= 18 && age < 65 && hasLicense) {
  console.log("Can drive");
} else if (age >= 65 && hasGoodVision) {
  console.log("Senior driver");
} else {
  console.log("Cannot drive");
}

// Range checking
if (score >= 90) {
  grade = "A";
} else if (score >= 80) {
  grade = "B";
} else if (score >= 70) {
  grade = "C";
}
```

**When to Use Switch:**

```javascript
// Discrete value matching
switch (day) {
  case 1:
    dayName = "Monday";
    break;
  case 2:
    dayName = "Tuesday";
    break;
  case 3:
    dayName = "Wednesday";
    break;
  default:
    dayName = "Invalid day";
}

// Fall-through example
switch (month) {
  case 12:
  case 1:
  case 2:
    season = "Winter";
    break;
  case 3:
  case 4:
  case 5:
    season = "Spring";
    break;
}
```

### 4. Loops

#### While Loop

```javascript
var num = 1;
while (num <= 10) {
  console.log(num);
  num++;
}
```

#### Do-While Loop

```javascript
var num = 1;
do {
  console.log(num);
  num++;
} while (num <= 10);
```

#### For Loop

```javascript
for (var i = 1; i <= 10; i++) {
  console.log(i);
}
```

### Loops Comparison Table

| **Aspect**             | **For Loop**                        | **While Loop**                      | **Do-While Loop**                   |
| ---------------------- | ----------------------------------- | ----------------------------------- | ----------------------------------- |
| **Structure**          | `for(init; condition; increment)`   | `while(condition)`                  | `do { } while(condition)`           |
| **Execution**          | Tests condition before execution    | Tests condition before execution    | Tests condition after execution     |
| **Minimum Executions** | 0 times (if condition false)        | 0 times (if condition false)        | At least 1 time (always)            |
| **Best Use Case**      | Known number of iterations          | Unknown iterations, condition-based | When you need to run at least once  |
| **Counter Management** | Built-in initialization & increment | Manual counter management           | Manual counter management           |
| **Readability**        | Compact, all loop logic in one line | Condition clearly visible           | Entry-controlled vs exit-controlled |
| **Common Usage**       | Arrays, counting, fixed iterations  | User input validation, file reading | Menu systems, input validation      |

**Detailed Examples:**

**1. For Loop - Best for Known Iterations:**

```javascript
// Iterating through arrays
const fruits = ["apple", "banana", "orange"];
for (let i = 0; i < fruits.length; i++) {
  console.log(fruits[i]);
}

// Countdown
for (let i = 10; i >= 1; i--) {
  console.log(i);
}

// Table generation
for (let i = 1; i <= 10; i++) {
  console.log(`5 x ${i} = ${5 * i}`);
}
```

**2. While Loop - Best for Condition-Based Iterations:**

```javascript
// User input validation
let userInput;
while (userInput !== "exit") {
  userInput = prompt('Enter command (type "exit" to quit):');
  console.log(`You entered: ${userInput}`);
}

// Finding elements
let numbers = [1, 3, 5, 8, 9];
let i = 0;
while (i < numbers.length && numbers[i] % 2 !== 0) {
  i++;
}
console.log(`First even number at index: ${i}`);

// Random number generation
let randomNum;
while (randomNum !== 7) {
  randomNum = Math.floor(Math.random() * 10) + 1;
  console.log(`Generated: ${randomNum}`);
}
```

**3. Do-While Loop - Best for "At Least Once" Scenarios:**

```javascript
// Menu system
let choice;
do {
  console.log("1. View Profile");
  console.log("2. Edit Settings");
  console.log("3. Exit");
  choice = prompt("Choose an option:");

  switch (choice) {
    case "1":
      console.log("Viewing profile...");
      break;
    case "2":
      console.log("Editing settings...");
      break;
    case "3":
      console.log("Goodbye!");
      break;
    default:
      console.log("Invalid choice, try again.");
  }
} while (choice !== "3");

// Input validation with guaranteed execution
let password;
do {
  password = prompt("Enter password (min 6 characters):");
  if (password.length < 6) {
    console.log("Password too short!");
  }
} while (password.length < 6);

// Game loop
let playAgain;
do {
  console.log("Playing game...");
  // Game logic here
  playAgain = confirm("Play again?");
} while (playAgain);
```

**Key Decision Factors:**

- **Use For Loop when:** You know exact number of iterations, working with arrays/collections
- **Use While Loop when:** Condition-dependent iterations, don't know how many times to loop
- **Use Do-While Loop when:** Need to execute at least once, menu systems, input validation

### Infinite Loops and Loop Control

**Creating Infinite Loops:**

```javascript
// 1. For loop infinite syntax
for (;;) {
  console.log("This runs forever!");
  // Need break statement to exit
}

// 2. While loop infinite
while (true) {
  console.log("This also runs forever!");
  // Need break statement to exit
}

// 3. Do-while infinite
do {
  console.log("This runs forever too!");
} while (true);
```

**Practical Infinite Loop Examples:**

```javascript
// Server-like continuous operation
for (;;) {
  let userInput = prompt("Enter command ('quit' to exit):");

  if (userInput === "quit") {
    break; // Exit the infinite loop
  }

  if (userInput === "help") {
    console.log("Available commands: help, status, quit");
    continue; // Skip to next iteration
  }

  if (userInput === "status") {
    console.log("System running normally");
    continue;
  }

  console.log("Unknown command. Type 'help' for assistance.");
}

// Game main loop
for (;;) {
  let gameState = updateGame();
  renderGame();

  if (gameState === "gameOver") {
    break;
  }

  // Add delay for frame rate control
  setTimeout(() => {}, 16); // ~60 FPS
}
```

**Loop Control Statements:**

```javascript
// break - exits the loop completely
for (let i = 0; i < 10; i++) {
  if (i === 5) {
    break; // Exits when i equals 5
  }
  console.log(i); // Prints: 0, 1, 2, 3, 4
}

// continue - skips current iteration, continues with next
for (let i = 0; i < 5; i++) {
  if (i === 2) {
    continue; // Skips when i equals 2
  }
  console.log(i); // Prints: 0, 1, 3, 4
}

// Labeled break/continue for nested loops
outer: for (let i = 0; i < 3; i++) {
  inner: for (let j = 0; j < 3; j++) {
    if (i === 1 && j === 1) {
      break outer; // Breaks out of both loops
    }
    console.log(`i=${i}, j=${j}`);
  }
}
```

**⚠️ Important Notes:**

- **Always provide an exit condition** for infinite loops
- Use `break` to exit loops early
- Use `continue` to skip current iteration
- **Avoid accidental infinite loops** - they can crash browsers/applications
- Consider using `setTimeout` or `setInterval` for continuous operations instead

---

## Functions

### Function Declaration

```javascript
function sum(a, b) {
  return a + b;
}
```

### Function Expression

```javascript
var sum = function (a, b) {
  return a + b;
};
```

### Arrow Functions (ES6)

```javascript
const sum = (a, b) => a + b;
```

### Function Parameters vs Arguments

- **Parameters**: Names in function definition
- **Arguments**: Actual values passed to function

### Default Parameters (ES6)

```javascript
function multiply(a, b = 5) {
  return a * b;
}
```

---

## Arrays

### Array Fundamentals

**Key Concepts:**

- **Iterable**: Object where you can use the for-of loop
- **Array-like object**: Any object with length property and uses indexes to access items
- **Arrays as Objects**: Arrays in JavaScript are a specific type of object that has numeric keys (indices) and a length property
- **typeof Operator**: The typeof operator returns "object" for both arrays and regular objects

**Definition**: JavaScript Array is a data structure that allows you to store and organize multiple values within a single variable. It is a versatile and dynamic object that can hold various data types, including numbers, strings, objects, and even other arrays. Arrays in JavaScript are zero-indexed.

### Creating Arrays

**Method 1: Array Constructor**

```javascript
let fruits = new Array("apple", "orange", "banana");
console.log(fruits); // ['apple', 'orange', 'banana']
```

**Method 2: Array Literal (Recommended)**

```javascript
let fruits = ["apple", "orange", "banana"];
console.log(fruits); // ['apple', 'orange', 'banana']

// Creating empty array
let arr = [];
console.log(typeof arr); // "object"
```

### Accessing and Modifying Elements

**Accessing Elements:**

```javascript
let fruits = ["apple", "orange", "banana"];
console.log(fruits[0]); // "apple"
console.log(fruits[2]); // "banana"
console.log(fruits[3]); // undefined (out of bounds)
```

**Modifying Elements:**

```javascript
let fruits = ["apple", "orange", "banana"];
fruits[2] = "mango";
console.log(fruits); // ["apple", "orange", "mango"]
```

### Array Access Errors and Edge Cases

**Understanding Your Example:**

```javascript
let arr = ["xyz", "abc", 1];
console.log(arr); // ["xyz", "abc", 1] - ✅ This works perfectly
```

**When Array Access Causes Errors:**

**1. Accessing Out-of-Bounds Indices (No Error, Returns `undefined`):**

```javascript
let arr = ["xyz", "abc", 1];
console.log(arr[5]); // undefined (not an error!)
console.log(arr[-1]); // undefined (negative indices don't work like Python)
console.log(arr[100]); // undefined
```

**2. Syntax Errors - Missing Semicolons:**

```javascript
// ❌ Potential issue: Missing semicolon can cause problems
let arr = ["xyz", "abc", 1]; // Missing semicolon
console.log(arr); // This might work, but it's not good practice

// ✅ Better practice: Always use semicolons
let arr = ["xyz", "abc", 1];
console.log(arr);
```

**3. TypeError - Calling Array Methods on Non-Arrays:**

```javascript
// ❌ This will cause TypeError
let notAnArray = null;
console.log(notAnArray.push("item")); // TypeError: Cannot read property 'push' of null

let alsoNotArray = undefined;
console.log(alsoNotArray.length); // TypeError: Cannot read property 'length' of undefined
```

**4. ReferenceError - Accessing Undeclared Variables:**

```javascript
// ❌ ReferenceError
console.log(undeclaredArray); // ReferenceError: undeclaredArray is not defined

// ❌ Using array before declaration (with let/const)
console.log(myArr); // ReferenceError: Cannot access 'myArr' before initialization
let myArr = [1, 2, 3];
```

**5. Common Array Access Mistakes:**

**Wrong Property Access:**

```javascript
let arr = ["xyz", "abc", 1];

// ❌ Wrong way to access array elements
console.log(arr."0"); // SyntaxError: Unexpected string
console.log(arr.xyz); // undefined (treats 'xyz' as property name, not index)

// ✅ Correct ways
console.log(arr[0]); // "xyz"
console.log(arr["0"]); // "xyz" (also works)
```

**Method Call Errors:**

```javascript
let arr = ["xyz", "abc", 1];

// ❌ Calling non-existent methods
console.log(arr.size()); // TypeError: arr.size is not a function

// ✅ Correct property/method
console.log(arr.length); // 3 (property, not method)
console.log(arr.push("new item")); // 4 (returns new length)
```

**6. Safe Array Access Patterns:**

**Using Optional Chaining (ES2020):**

```javascript
let arr = ["xyz", "abc", 1];
let possiblyNull = null;

// ✅ Safe access
console.log(arr?.[0]); // "xyz"
console.log(possiblyNull?.[0]); // undefined (no error)
console.log(possiblyNull?.length); // undefined (no error)
```

**Checking Array Existence:**

```javascript
// ✅ Safe array access
function safeArrayAccess(arr, index) {
  if (Array.isArray(arr) && index >= 0 && index < arr.length) {
    return arr[index];
  }
  return undefined;
}

console.log(safeArrayAccess(["xyz", "abc", 1], 0)); // "xyz"
console.log(safeArrayAccess(null, 0)); // undefined
console.log(safeArrayAccess(["xyz", "abc", 1], 10)); // undefined
```

**7. Array Destructuring Errors:**

```javascript
let arr = ["xyz", "abc", 1];

// ❌ Destructuring non-iterable
let notArray = null;
let [first] = notArray; // TypeError: notArray is not iterable

// ✅ Safe destructuring with default values
let [first = "default", second = "default"] = arr || [];
console.log(first); // "xyz"

// ✅ Destructuring with more variables than elements (no error)
let [a, b, c, d, e] = arr;
console.log(a); // "xyz"
console.log(e); // undefined (no error)
```

**8. Real-World Error Prevention:**

**Input Validation:**

```javascript
function processArray(inputArray) {
  // ✅ Always validate input
  if (!Array.isArray(inputArray)) {
    console.error("Expected an array, got:", typeof inputArray);
    return;
  }

  if (inputArray.length === 0) {
    console.warn("Array is empty");
    return;
  }

  // Safe to process
  inputArray.forEach((item, index) => {
    console.log(`Item ${index}: ${item}`);
  });
}

// Usage
processArray(["xyz", "abc", 1]); // Works fine
processArray(null); // Error message, no crash
processArray([]); // Warning message, no crash
```

**Key Takeaways:**

- JavaScript arrays don't throw errors for out-of-bounds access (returns `undefined`)
- Most array errors come from trying to use array methods on non-arrays
- Always validate that variables are arrays before using array methods
- Use optional chaining (`?.`) for safer property access
- Include semicolons to avoid potential parsing issues

### Array Traversal Methods

**1. Traditional for Loop:**

```javascript
let fruits = ["apple", "banana", "orange"];
for (let i = 0; i < fruits.length; i++) {
  console.log(fruits[i]);
}
```

**2. for...of Loop (Iterates over values):**

```javascript
for (let item of fruits) {
  console.log(item); // Prints: apple, banana, orange
}
```

**3. for...in Loop (Iterates over indices):**

```javascript
for (let index in fruits) {
  console.log(index); // Prints: 0, 1, 2
  console.log(fruits[index]); // Prints the values
}
```

**4. forEach Method:**

```javascript
fruits.forEach((currentElement, index, array) => {
  console.log(`${currentElement} at index ${index}`);
});
// Note: forEach doesn't return a value
```

**5. map Method:**

```javascript
const upperCaseFruits = fruits.map((currentElement, index, array) => {
  return currentElement.toUpperCase();
});
console.log(upperCaseFruits); // ["APPLE", "BANANA", "ORANGE"]
console.log(fruits); // Original array unchanged
```

### forEach vs map Comparison

| **Aspect**       | **forEach**                                  | **map**                                         |
| ---------------- | -------------------------------------------- | ----------------------------------------------- |
| **Return Value** | `undefined`                                  | New array with transformed elements             |
| **Purpose**      | Perform side effects                         | Transform elements into new array               |
| **Chaining**     | Cannot be chained                            | Can be chained with other array methods         |
| **Use Case**     | When you need to iterate and perform actions | When you need to create a new transformed array |

**Example - Multiply each element by 2:**

```javascript
const numbers = [1, 2, 3, 4, 5];

// Using forEach (performs action, no return)
numbers.forEach((element) => {
  console.log(element * 2); // Prints: 2, 4, 6, 8, 10
});

// Using map (creates new array)
const doubledNumbers = numbers.map((element) => {
  return element * 2;
});
console.log(doubledNumbers); // [2, 4, 6, 8, 10]
```

### Array Slicing: slice()

**slice() Method:**

- Returns a shallow copy of a portion of an array into a new array object.
- Does **not** modify the original array.
- Syntax: `array.slice(start, end)`
  - `start`: Index to begin extraction (inclusive)
  - `end`: Index to end extraction (exclusive)
  - If omitted, extracts to end of array

**Examples:**

```javascript
const arr = ["a", "b", "c", "d", "e"];

console.log(arr.slice(1, 4)); // ["b", "c", "d"]
console.log(arr.slice(2)); // ["c", "d", "e"]
console.log(arr.slice(-2)); // ["d", "e"]
console.log(arr.slice()); // ["a", "b", "c", "d", "e"] (full copy)
```

**Key Points:**

- Negative indices count from the end
- Original array is unchanged
- Useful for copying arrays or extracting subarrays

### Array CRUD Operations

**Adding Elements:**

**1. push() - Add to end (returns new length):**

```javascript
let fruits = ["apple", "orange"];
let newLength = fruits.push("banana");
console.log(fruits); // ["apple", "orange", "banana"]
console.log(newLength); // 3
```

**2. unshift() - Add to beginning (returns new length):**

```javascript
let fruits = ["apple", "orange"];
let newLength = fruits.unshift("banana");
console.log(fruits); // ["banana", "apple", "orange"]
```

**Removing Elements:**

**3. pop() - Remove from end (returns removed element):**

```javascript
let fruits = ["apple", "orange", "banana"];
let removed = fruits.pop();
console.log(fruits); // ["apple", "orange"]
console.log(removed); // "banana"
```

**4. shift() - Remove from beginning (returns removed element):**

```javascript
let fruits = ["apple", "orange", "banana"];
let removed = fruits.shift();
console.log(fruits); // ["orange", "banana"]
console.log(removed); // "apple"
```

### Advanced Array Manipulation - splice()

**splice() Method**: Changes array contents by removing/replacing existing elements and/or adding new elements in place.

**Syntax**: `splice(start, deleteCount, item1, item2, ...itemN)`

**Examples:**

```javascript
let fruits = ["apple", "orange", "banana", "mango"];

// Replace element at index 1
fruits.splice(1, 1, "grapes");
console.log(fruits); // ["apple", "grapes", "banana", "mango"]

// Add element without removing
fruits.splice(2, 0, "kiwi");
console.log(fruits); // ["apple", "grapes", "kiwi", "banana", "mango"]

// Add at end
fruits.splice(-1, 0, "pineapple");
console.log(fruits); // ["apple", "grapes", "kiwi", "banana", "pineapple", "mango"]
```

### Array Searching Methods

**Basic Search Methods:**

**1. indexOf() - Find first occurrence:**

```javascript
const numbers = [1, 2, 3, 4, 6, 5, 6, 7, 8, 9];
console.log(numbers.indexOf(6)); // 4 (first occurrence)
console.log(numbers.indexOf(6, 5)); // 6 (search from index 5)
console.log(numbers.indexOf(10)); // -1 (not found)
```

**2. lastIndexOf() - Find last occurrence:**

```javascript
console.log(numbers.lastIndexOf(6)); // 6 (last occurrence)
```

**3. includes() - Check if element exists:**

```javascript
console.log(numbers.includes(5)); // true
console.log(numbers.includes(10)); // false
```

### Array Filtering: filter()

**filter() Method:**

- Creates a new array with all elements that pass the test implemented by the provided function.
- Does **not** modify the original array.
- Syntax: `array.filter(callbackFn, thisArg)`

**Basic Usage:**

```javascript
const numbers = [1, 2, 3, 4, 5, 6];
const even = numbers.filter((num) => num % 2 === 0);
console.log(even); // [2, 4, 6]
```

**Case 1: Filtering Odd Numbers**

```javascript
const odd = numbers.filter((num) => num % 2 !== 0);
console.log(odd); // [1, 3, 5]
```

**Case 2: Filtering by Value (Remove Specific Value)**

```javascript
const withoutThree = numbers.filter((num) => num !== 3);
console.log(withoutThree); // [1, 2, 4, 5, 6]
```

**Case 3: Filtering Objects by Property**

```javascript
const users = [
  { name: "Alice", active: true },
  { name: "Bob", active: false },
  { name: "Carol", active: true },
];
const activeUsers = users.filter((user) => user.active);
console.log(activeUsers); // [{ name: "Alice", active: true }, { name: "Carol", active: true }]
```

**Case 4: Filtering Strings by Length or Content**

```javascript
const words = ["apple", "bat", "carrot", "dog"];
const longWords = words.filter((word) => word.length > 3);
console.log(longWords); // ["apple", "carrot"]

const containsA = words.filter((word) => word.includes("a"));
console.log(containsA); // ["apple", "carrot"]
```

**Case 5: Filtering Unique Values (Remove Duplicates)**

```javascript
const nums = [1, 2, 2, 3, 4, 4, 5];
const unique = nums.filter((num, idx, arr) => arr.indexOf(num) === idx);
console.log(unique); // [1, 2, 3, 4, 5]
```

**Case 6: Filtering with Index or Array Arguments**

```javascript
const numbers = [10, 20, 30, 40, 50];
const everyOther = numbers.filter((num, idx) => idx % 2 === 0);
console.log(everyOther); // [10, 30, 50]
```

**Case 7: Filtering Falsy Values (Truthy Filter)**

```javascript
const mixed = [0, "hello", false, "", 42, null, undefined];
const truthy = mixed.filter(Boolean);
console.log(truthy); // ["hello", 42]
```

**Case 8: Filtering Nested Arrays**

```javascript
const arrs = [[1], [], [2, 3], [], [4]];
const nonEmpty = arrs.filter((subArr) => subArr.length > 0);
console.log(nonEmpty); // [[1], [2, 3], [4]]
```

**Case 9: Filtering by Custom Condition**

```javascript
const ages = [12, 17, 19, 24, 15];
const adults = ages.filter((age) => age >= 18);
console.log(adults); // [19, 24]
```

**Key Points:**

- `filter()` always returns a new array
- Callback receives (element, index, array)
- Use for selection, removal, or transformation based on condition

---

## Functions

### Function Declaration

```javascript
function sum(a, b) {
  return a + b;
}
```

### Function Expression

```javascript
var sum = function (a, b) {
  return a + b;
};
```

### Arrow Functions (ES6)

```javascript
const sum = (a, b) => a + b;
```

### Function Parameters vs Arguments

- **Parameters**: Names in function definition
- **Arguments**: Actual values passed to function

### Default Parameters (ES6)

```javascript
function multiply(a, b = 5) {
  return a * b;
}
```

---

## Arrays

### Array Fundamentals

**Key Concepts:**

- **Iterable**: Object where you can use the for-of loop
- **Array-like object**: Any object with length property and uses indexes to access items
- **Arrays as Objects**: Arrays in JavaScript are a specific type of object that has numeric keys (indices) and a length property
- **typeof Operator**: The typeof operator returns "object" for both arrays and regular objects

**Definition**: JavaScript Array is a data structure that allows you to store and organize multiple values within a single variable. It is a versatile and dynamic object that can hold various data types, including numbers, strings, objects, and even other arrays. Arrays in JavaScript are zero-indexed.

### Creating Arrays

**Method 1: Array Constructor**

```javascript
let fruits = new Array("apple", "orange", "banana");
console.log(fruits); // ['apple', 'orange', 'banana']
```

**Method 2: Array Literal (Recommended)**

```javascript
let fruits = ["apple", "orange", "banana"];
console.log(fruits); // ['apple', 'orange', 'banana']

// Creating empty array
let arr = [];
console.log(typeof arr); // "object"
```

### Accessing and Modifying Elements

**Accessing Elements:**

```javascript
let fruits = ["apple", "orange", "banana"];
console.log(fruits[0]); // "apple"
console.log(fruits[2]); // "banana"
console.log(fruits[3]); // undefined (out of bounds)
```

**Modifying Elements:**

```javascript
let fruits = ["apple", "orange", "banana"];
fruits[2] = "mango";
console.log(fruits); // ["apple", "orange", "mango"]
```

### Array Access Errors and Edge Cases

**Understanding Your Example:**

```javascript
let arr = ["xyz", "abc", 1];
console.log(arr); // ["xyz", "abc", 1] - ✅ This works perfectly
```

**When Array Access Causes Errors:**

**1. Accessing Out-of-Bounds Indices (No Error, Returns `undefined`):**

```javascript
let arr = ["xyz", "abc", 1];
console.log(arr[5]); // undefined (not an error!)
console.log(arr[-1]); // undefined (negative indices don't work like Python)
console.log(arr[100]); // undefined
```

**2. Syntax Errors - Missing Semicolons:**

```javascript
// ❌ Potential issue: Missing semicolon can cause problems
let arr = ["xyz", "abc", 1]; // Missing semicolon
console.log(arr); // This might work, but it's not good practice

// ✅ Better practice: Always use semicolons
let arr = ["xyz", "abc", 1];
console.log(arr);
```

**3. TypeError - Calling Array Methods on Non-Arrays:**

```javascript
// ❌ This will cause TypeError
let notAnArray = null;
console.log(notAnArray.push("item")); // TypeError: Cannot read property 'push' of null

let alsoNotArray = undefined;
console.log(alsoNotArray.length); // TypeError: Cannot read property 'length' of undefined
```

**4. ReferenceError - Accessing Undeclared Variables:**

```javascript
// ❌ ReferenceError
console.log(undeclaredArray); // ReferenceError: undeclaredArray is not defined

// ❌ Using array before declaration (with let/const)
console.log(myArr); // ReferenceError: Cannot access 'myArr' before initialization
let myArr = [1, 2, 3];
```

**5. Common Array Access Mistakes:**

**Wrong Property Access:**

```javascript
let arr = ["xyz", "abc", 1];

// ❌ Wrong way to access array elements
console.log(arr."0"); // SyntaxError: Unexpected string
console.log(arr.xyz); // undefined (treats 'xyz' as property name, not index)

// ✅ Correct ways
console.log(arr[0]); // "xyz"
console.log(arr["0"]); // "xyz" (also works)
```

**Method Call Errors:**

```javascript
let arr = ["xyz", "abc", 1];

// ❌ Calling non-existent methods
console.log(arr.size()); // TypeError: arr.size is not a function

// ✅ Correct property/method
console.log(arr.length); // 3 (property, not method)
console.log(arr.push("new item")); // 4 (returns new length)
```

**6. Safe Array Access Patterns:**

**Using Optional Chaining (ES2020):**

```javascript
let arr = ["xyz", "abc", 1];
let possiblyNull = null;

// ✅ Safe access
console.log(arr?.[0]); // "xyz"
console.log(possiblyNull?.[0]); // undefined (no error)
console.log(possiblyNull?.length); // undefined (no error)
```

**Checking Array Existence:**

```javascript
// ✅ Safe array access
function safeArrayAccess(arr, index) {
  if (Array.isArray(arr) && index >= 0 && index < arr.length) {
    return arr[index];
  }
  return undefined;
}

console.log(safeArrayAccess(["xyz", "abc", 1], 0)); // "xyz"
console.log(safeArrayAccess(null, 0)); // undefined
console.log(safeArrayAccess(["xyz", "abc", 1], 10)); // undefined
```

**7. Array Destructuring Errors:**

```javascript
let arr = ["xyz", "abc", 1];

// ❌ Destructuring non-iterable
let notArray = null;
let [first] = notArray; // TypeError: notArray is not iterable

// ✅ Safe destructuring with default values
let [first = "default", second = "default"] = arr || [];
console.log(first); // "xyz"

// ✅ Destructuring with more variables than elements (no error)
let [a, b, c, d, e] = arr;
console.log(a); // "xyz"
console.log(e); // undefined (no error)
```

**8. Real-World Error Prevention:**

**Input Validation:**

```javascript
function processArray(inputArray) {
  // ✅ Always validate input
  if (!Array.isArray(inputArray)) {
    console.error("Expected an array, got:", typeof inputArray);
    return;
  }

  if (inputArray.length === 0) {
    console.warn("Array is empty");
    return;
  }

  // Safe to process
  inputArray.forEach((item, index) => {
    console.log(`Item ${index}: ${item}`);
  });
}

// Usage
processArray(["xyz", "abc", 1]); // Works fine
processArray(null); // Error message, no crash
processArray([]); // Warning message, no crash
```

**Key Takeaways:**

- JavaScript arrays don't throw errors for out-of-bounds access (returns `undefined`)
- Most array errors come from trying to use array methods on non-arrays
- Always validate that variables are arrays before using array methods
- Use optional chaining (`?.`) for safer property access
- Include semicolons to avoid potential parsing issues

### Array Traversal Methods

**1. Traditional for Loop:**

```javascript
let fruits = ["apple", "banana", "orange"];
for (let i = 0; i < fruits.length; i++) {
  console.log(fruits[i]);
}
```

**2. for...of Loop (Iterates over values):**

```javascript
for (let item of fruits) {
  console.log(item); // Prints: apple, banana, orange
}
```

**3. for...in Loop (Iterates over indices):**

```javascript
for (let index in fruits) {
  console.log(index); // Prints: 0, 1, 2
  console.log(fruits[index]); // Prints the values
}
```

**4. forEach Method:**

```javascript
fruits.forEach((currentElement, index, array) => {
  console.log(`${currentElement} at index ${index}`);
});
// Note: forEach doesn't return a value
```

**5. map Method:**

```javascript
const upperCaseFruits = fruits.map((currentElement, index, array) => {
  return currentElement.toUpperCase();
});
console.log(upperCaseFruits); // ["APPLE", "BANANA", "ORANGE"]
console.log(fruits); // Original array unchanged
```

### forEach vs map Comparison

| **Aspect**       | **forEach**                                  | **map**                                         |
| ---------------- | -------------------------------------------- | ----------------------------------------------- |
| **Return Value** | `undefined`                                  | New array with transformed elements             |
| **Purpose**      | Perform side effects                         | Transform elements into new array               |
| **Chaining**     | Cannot be chained                            | Can be chained with other array methods         |
| **Use Case**     | When you need to iterate and perform actions | When you need to create a new transformed array |

**Example - Multiply each element by 2:**

```javascript
const numbers = [1, 2, 3, 4, 5];

// Using forEach (performs action, no return)
numbers.forEach((element) => {
  console.log(element * 2); // Prints: 2, 4, 6, 8, 10
});

// Using map (creates new array)
const doubledNumbers = numbers.map((element) => {
  return element * 2;
});
console.log(doubledNumbers); // [2, 4, 6, 8, 10]
```

### Array Slicing: slice()

**slice() Method:**

- Returns a shallow copy of a portion of an array into a new array object.
- Does **not** modify the original array.
- Syntax: `array.slice(start, end)`
  - `start`: Index to begin extraction (inclusive)
  - `end`: Index to end extraction (exclusive)
  - If omitted, extracts to end of array

**Examples:**

```javascript
const arr = ["a", "b", "c", "d", "e"];

console.log(arr.slice(1, 4)); // ["b", "c", "d"]
console.log(arr.slice(2)); // ["c", "d", "e"]
console.log(arr.slice(-2)); // ["d", "e"]
console.log(arr.slice()); // ["a", "b", "c", "d", "e"] (full copy)
```

**Key Points:**

- Negative indices count from the end
- Original array is unchanged
- Useful for copying arrays or extracting subarrays

### Array CRUD Operations

**Adding Elements:**

**1. push() - Add to end (returns new length):**

```javascript
let fruits = ["apple", "orange"];
let newLength = fruits.push("banana");
console.log(fruits); // ["apple", "orange", "banana"]
console.log(newLength); // 3
```

**2. unshift() - Add to beginning (returns new length):**

```javascript
let fruits = ["apple", "orange"];
let newLength = fruits.unshift("banana");
console.log(fruits); // ["banana", "apple", "orange"]
```

**Removing Elements:**

**3. pop() - Remove from end (returns removed element):**

```javascript
let fruits = ["apple", "orange", "banana"];
let removed = fruits.pop();
console.log(fruits); // ["apple", "orange"]
console.log(removed); // "banana"
```

**4. shift() - Remove from beginning (returns removed element):**

```javascript
let fruits = ["apple", "orange", "banana"];
let removed = fruits.shift();
console.log(fruits); // ["orange", "banana"]
console.log(removed); // "apple"
```

### Advanced Array Manipulation - splice()

**splice() Method**: Changes array contents by removing/replacing existing elements and/or adding new elements in place.

**Syntax**: `splice(start, deleteCount, item1, item2, ...itemN)`

**Examples:**

```javascript
let fruits = ["apple", "orange", "banana", "mango"];

// Replace element at index 1
fruits.splice(1, 1, "grapes");
console.log(fruits); // ["apple", "grapes", "banana", "mango"]

// Add element without removing
fruits.splice(2, 0, "kiwi");
console.log(fruits); // ["apple", "grapes", "kiwi", "banana", "mango"]

// Add at end
fruits.splice(-1, 0, "pineapple");
console.log(fruits); // ["apple", "grapes", "kiwi", "banana", "pineapple", "mango"]
```

### Array Searching Methods

**Basic Search Methods:**

**1. indexOf() - Find first occurrence:**

```javascript
const numbers = [1, 2, 3, 4, 6, 5, 6, 7, 8, 9];
console.log(numbers.indexOf(6)); // 4 (first occurrence)
console.log(numbers.indexOf(6, 5)); // 6 (search from index 5)
console.log(numbers.indexOf(10)); // -1 (not found)
```

**2. lastIndexOf() - Find last occurrence:**

```javascript
console.log(numbers.lastIndexOf(6)); // 6 (last occurrence)
```

**3. includes() - Check if element exists:**

```javascript
console.log(numbers.includes(5)); // true
console.log(numbers.includes(10)); // false
```

### Array Filtering: filter()

**filter() Method:**

- Creates a new array with all elements that pass the test implemented by the provided function.
- Does **not** modify the original array.
- Syntax: `array.filter(callbackFn, thisArg)`

**Basic Usage:**

```javascript
const numbers = [1, 2, 3, 4, 5, 6];
const even = numbers.filter((num) => num % 2 === 0);
console.log(even); // [2, 4, 6]
```

**Case 1: Filtering Odd Numbers**

```javascript
const odd = numbers.filter((num) => num % 2 !== 0);
console.log(odd); // [1, 3, 5]
```

**Case 2: Filtering by Value (Remove Specific Value)**

```javascript
const withoutThree = numbers.filter((num) => num !== 3);
console.log(withoutThree); // [1, 2, 4, 5, 6]
```

**Case 3: Filtering Objects by Property**

```javascript
const users = [
  { name: "Alice", active: true },
  { name: "Bob", active: false },
  { name: "Carol", active: true },
];
const activeUsers = users.filter((user) => user.active);
console.log(activeUsers); // [{ name: "Alice", active: true }, { name: "Carol", active: true }]
```

**Case 4: Filtering Strings by Length or Content**

```javascript
const words = ["apple", "bat", "carrot", "dog"];
const longWords = words.filter((word) => word.length > 3);
console.log(longWords); // ["apple", "carrot"]

const containsA = words.filter((word) => word.includes("a"));
console.log(containsA); // ["apple", "carrot"]
```

**Case 5: Filtering Unique Values (Remove Duplicates)**

```javascript
const nums = [1, 2, 2, 3, 4, 4, 5];
const unique = nums.filter((num, idx, arr) => arr.indexOf(num) === idx);
console.log(unique); // [1, 2, 3, 4, 5]
```

**Case 6: Filtering with Index or Array Arguments**

```javascript
const numbers = [10, 20, 30, 40, 50];
const everyOther = numbers.filter((num, idx) => idx % 2 === 0);
console.log(everyOther); // [10, 30, 50]
```

**Case 7: Filtering Falsy Values (Truthy Filter)**

```javascript
const mixed = [0, "hello", false, "", 42, null, undefined];
const truthy = mixed.filter(Boolean);
console.log(truthy); // ["hello", 42]
```

**Case 8: Filtering Nested Arrays**

```javascript
const arrs = [[1], [], [2, 3], [], [4]];
const nonEmpty = arrs.filter((subArr) => subArr.length > 0);
console.log(nonEmpty); // [[1], [2, 3], [4]]
```

**Case 9: Filtering by Custom Condition**

```javascript
const ages = [12, 17, 19, 24, 15];
const adults = ages.filter((age) => age >= 18);
console.log(adults); // [19, 24]
```

**Key Points:**

- `filter()` always returns a new array
- Callback receives (element, index, array)
- Use for selection, removal, or transformation based on condition

---

## Functions

### Function Declaration

```javascript
function sum(a, b) {
  return a + b;
}
```

### Function Expression

```javascript
var sum = function (a, b) {
  return a + b;
};
```

### Arrow Functions (ES6)

```javascript
const sum = (a, b) => a + b;
```

### Function Parameters vs Arguments

- **Parameters**: Names in function definition
- **Arguments**: Actual values passed to function

### Default Parameters (ES6)

```javascript
function multiply(a, b = 5) {
  return a * b;
}
```

---

## Arrays

### Array Fundamentals

**Key Concepts:**

- **Iterable**: Object where you can use the for-of loop
- **Array-like object**: Any object with length property and uses indexes to access items
- **Arrays as Objects**: Arrays in JavaScript are a specific type of object that has numeric keys (indices) and a length property
- **typeof Operator**: The typeof operator returns "object" for both arrays and regular objects

**Definition**: JavaScript Array is a data structure that allows you to store and organize multiple values within a single variable. It is a versatile and dynamic object that can hold various data types, including numbers, strings, objects, and even other arrays. Arrays in JavaScript are zero-indexed.

### Creating Arrays

**Method 1: Array Constructor**

```javascript
let fruits = new Array("apple", "orange", "banana");
console.log(fruits); // ['apple', 'orange', 'banana']
```

**Method 2: Array Literal (Recommended)**

```javascript
let fruits = ["apple", "orange", "banana"];
console.log(fruits); // ['apple', 'orange', 'banana']

// Creating empty array
let arr = [];
console.log(typeof arr); // "object"
```

### Accessing and Modifying Elements

**Accessing Elements:**

```javascript
let fruits = ["apple", "orange", "banana"];
console.log(fruits[0]); // "apple"
console.log(fruits[2]); // "banana"
console.log(fruits[3]); // undefined (out of bounds)
```

**Modifying Elements:**

```javascript
let fruits = ["apple", "orange", "banana"];
fruits[2] = "mango";
console.log(fruits); // ["apple", "orange", "mango"]
```

### Array Access Errors and Edge Cases

**Understanding Your Example:**

```javascript
let arr = ["xyz", "abc", 1];
console.log(arr); // ["xyz", "abc", 1] - ✅ This works perfectly
```

**When Array Access Causes Errors:**

**1. Accessing Out-of-Bounds Indices (No Error, Returns `undefined`):**

```javascript
let arr = ["xyz", "abc", 1];
console.log(arr[5]); // undefined (not an error!)
console.log(arr[-1]); // undefined (negative indices don't work like Python)
console.log(arr[100]); // undefined
```

**2. Syntax Errors - Missing Semicolons:**

```javascript
// ❌ Potential issue: Missing semicolon can cause problems
let arr = ["xyz", "abc", 1]; // Missing semicolon
console.log(arr); // This might work, but it's not good practice

// ✅ Better practice: Always use semicolons
let arr = ["xyz", "abc", 1];
console.log(arr);
```

**3. TypeError - Calling Array Methods on Non-Arrays:**

```javascript
// ❌ This will cause TypeError
let notAnArray = null;
console.log(notAnArray.push("item")); // TypeError: Cannot read property 'push' of null

let alsoNotArray = undefined;
console.log(alsoNotArray.length); // TypeError: Cannot read property 'length' of undefined
```

**4. ReferenceError - Accessing Undeclared Variables:**

```javascript
// ❌ ReferenceError
console.log(undeclaredArray); // ReferenceError: undeclaredArray is not defined

// ❌ Using array before declaration (with let/const)
console.log(myArr); // ReferenceError: Cannot access 'myArr' before initialization
let myArr = [1, 2, 3];
```

**5. Common Array Access Mistakes:**

**Wrong Property Access:**

```javascript
let arr = ["xyz", "abc", 1];

// ❌ Wrong way to access array elements
console.log(arr."0"); // SyntaxError: Unexpected string
console.log(arr.xyz); // undefined (treats 'xyz' as property name, not index)

// ✅ Correct ways
console.log(arr[0]); // "xyz"
console.log(arr["0"]); // "xyz" (also works)
```

**Method Call Errors:**

```javascript
let arr = ["xyz", "abc", 1];

// ❌ Calling non-existent methods
console.log(arr.size()); // TypeError: arr.size is not a function

// ✅ Correct property/method
console.log(arr.length); // 3 (property, not method)
console.log(arr.push("new item")); // 4 (returns new length)
```

**6. Safe Array Access Patterns:**

**Using Optional Chaining (ES2020):**

```javascript
let arr = ["xyz", "abc", 1];
let possiblyNull = null;

// ✅ Safe access
console.log(arr?.[0]); // "xyz"
console.log(possiblyNull?.[0]); // undefined (no error)
console.log(possiblyNull?.length); // undefined (no error)
```

**Checking Array Existence:**

```javascript
// ✅ Safe array access
function safeArrayAccess(arr, index) {
  if (Array.isArray(arr) && index >= 0 && index < arr.length) {
    return arr[index];
  }
  return undefined;
}

console.log(safeArrayAccess(["xyz", "abc", 1], 0)); // "xyz"
console.log(safeArrayAccess(null, 0)); // undefined
console.log(safeArrayAccess(["xyz", "abc", 1], 10)); // undefined
```

**7. Array Destructuring Errors:**

```javascript
let arr = ["xyz", "abc", 1];

// ❌ Destructuring non-iterable
let notArray = null;
let [first] = notArray; // TypeError: notArray is not iterable

// ✅ Safe destructuring with default values
let [first = "default", second = "default"] = arr || [];
console.log(first); // "xyz"

// ✅ Destructuring with more variables than elements (no error)
let [a, b, c, d, e] = arr;
console.log(a); // "xyz"
console.log(e); // undefined (no error)
```

**8. Real-World Error Prevention:**

**Input Validation:**

```javascript
function processArray(inputArray) {
  // ✅ Always validate input
  if (!Array.isArray(inputArray)) {
    console.error("Expected an array, got:", typeof inputArray);
    return;
  }

  if (inputArray.length === 0) {
    console.warn("Array is empty");
    return;
  }

  // Safe to process
  inputArray.forEach((item, index) => {
    console.log(`Item ${index}: ${item}`);
  });
}

// Usage
processArray(["xyz", "abc", 1]); // Works fine
processArray(null); // Error message, no crash
processArray([]); // Warning message, no crash
```

**Key Takeaways:**

- JavaScript arrays don't throw errors for out-of-bounds access (returns `undefined`)
- Most array errors come from trying to use array methods on non-arrays
- Always validate that variables are arrays before using array methods
- Use optional chaining (`?.`) for safer property access
- Include semicolons to avoid potential parsing issues

### Array Traversal Methods

**1. Traditional for Loop:**

```javascript
let fruits = ["apple", "banana", "orange"];
for (let i = 0; i < fruits.length; i++) {
  console.log(fruits[i]);
}
```

**2. for...of Loop (Iterates over values):**

```javascript
for (let item of fruits) {
  console.log(item); // Prints: apple, banana, orange
}
```

**3. for...in Loop (Iterates over indices):**

```javascript
for (let index in fruits) {
  console.log(index); // Prints: 0, 1, 2
  console.log(fruits[index]); // Prints the values
}
```

**4. forEach Method:**

```javascript
fruits.forEach((currentElement, index, array) => {
  console.log(`${currentElement} at index ${index}`);
});
// Note: forEach doesn't return a value
```

**5. map Method:**

```javascript
const upperCaseFruits = fruits.map((currentElement, index, array) => {
  return currentElement.toUpperCase();
});
console.log(upperCaseFruits); // ["APPLE", "BANANA", "ORANGE"]
console.log(fruits); // Original array unchanged
```

### forEach vs map Comparison

| **Aspect**       | **forEach**                                  | **map**                                         |
| ---------------- | -------------------------------------------- | ----------------------------------------------- |
| **Return Value** | `undefined`                                  | New array with transformed elements             |
| **Purpose**      | Perform side effects                         | Transform elements into new array               |
| **Chaining**     | Cannot be chained                            | Can be chained with other array methods         |
| **Use Case**     | When you need to iterate and perform actions | When you need to create a new transformed array |

**Example - Multiply each element by 2:**

```javascript
const numbers = [1, 2, 3, 4, 5];

// Using forEach (performs action, no return)
numbers.forEach((element) => {
  console.log(element * 2); // Prints: 2, 4, 6, 8, 10
});

// Using map (creates new array)
const doubledNumbers = numbers.map((element) => {
  return element * 2;
});
console.log(doubledNumbers); // [2, 4, 6, 8, 10]
```

### Array Slicing: slice()

**slice() Method:**

- Returns a shallow copy of a portion of an array into a new array object.
- Does **not** modify the original array.
- Syntax: `array.slice(start, end)`
  - `start`: Index to begin extraction (inclusive)
  - `end`: Index to end extraction (exclusive)
  - If omitted, extracts to end of array

**Examples:**

```javascript
const arr = ["a", "b", "c", "d", "e"];

console.log(arr.slice(1, 4)); // ["b", "c", "d"]
console.log(arr.slice(2)); // ["c", "d", "e"]
console.log(arr.slice(-2)); // ["d", "e"]
console.log(arr.slice()); // ["a", "b", "c", "d", "e"] (full copy)
```

**Key Points:**

- Negative indices count from the end
- Original array is unchanged
- Useful for copying arrays or extracting subarrays

### Array CRUD Operations

**Adding Elements:**

**1. push() - Add to end (returns new length):**

```javascript
let fruits = ["apple", "orange"];
let newLength = fruits.push("banana");
console.log(fruits); // ["apple", "orange", "banana"]
console.log(newLength); // 3
```

**2. unshift() - Add to beginning (returns new length):**

```javascript
let fruits = ["apple", "orange"];
let newLength = fruits.unshift("banana");
console.log(fruits); // ["banana", "apple", "orange"]
```

**Removing Elements:**

**3. pop() - Remove from end (returns removed element):**

```javascript
let fruits = ["apple", "orange", "banana"];
let removed = fruits.pop();
console.log(fruits); // ["apple", "orange"]
console.log(removed); // "banana"
```

**4. shift() - Remove from beginning (returns removed element):**

```javascript
let fruits = ["apple", "orange", "banana"];
let removed = fruits.shift();
console.log(fruits); // ["orange", "banana"]
console.log(removed); // "apple"
```

### Advanced Array Manipulation - splice()

**splice() Method**: Changes array contents by removing/replacing existing elements and/or adding new elements in place.

**Syntax**: `splice(start, deleteCount, item1, item2, ...itemN)`

**Examples:**

```javascript
let fruits = ["apple", "orange", "banana", "mango"];

// Replace element at index 1
fruits.splice(1, 1, "grapes");
console.log(fruits); // ["apple", "grapes", "banana", "mango"]

// Add element without removing
fruits.splice(2, 0, "kiwi");
console.log(fruits); // ["apple", "grapes", "kiwi", "banana", "mango"]

// Add at end
fruits.splice(-1, 0, "pineapple");
console.log(fruits); // ["apple", "grapes", "kiwi", "banana", "pineapple", "mango"]
```

### Array Searching Methods

**Basic Search Methods:**

**1. indexOf() - Find first occurrence:**

```javascript
const numbers = [1, 2, 3, 4, 6, 5, 6, 7, 8, 9];
console.log(numbers.indexOf(6)); // 4 (first occurrence)
console.log(numbers.indexOf(6, 5)); // 6 (search from index 5)
console.log(numbers.indexOf(10)); // -1 (not found)
```

**2. lastIndexOf() - Find last occurrence:**

```javascript
console.log(numbers.lastIndexOf(6)); // 6 (last occurrence)
```

**3. includes() - Check if element exists:**

```javascript
console.log(numbers.includes(5)); // true
console.log(numbers.includes(10)); // false
```

### Array Filtering: filter()

**filter() Method:**

- Creates a new array with all elements that pass the test implemented by the provided function.
- Does **not** modify the original array.
- Syntax: `array.filter(callbackFn, thisArg)`

**Basic Usage:**

```javascript
const numbers = [1, 2, 3, 4, 5, 6];
const even = numbers.filter((num) => num % 2 === 0);
console.log(even); // [2, 4, 6]
```

**Case 1: Filtering Odd Numbers**

```javascript
const odd = numbers.filter((num) => num % 2 !== 0);
console.log(odd); // [1, 3, 5]
```

**Case 2: Filtering by Value (Remove Specific Value)**

```javascript
const withoutThree = numbers.filter((num) => num !== 3);
console.log(withoutThree); // [1, 2, 4, 5, 6]
```

**Case 3: Filtering Objects by Property**

```javascript
const users = [
  { name: "Alice", active: true },
  { name: "Bob", active: false },
  { name: "Carol", active: true },
];
const activeUsers = users.filter((user) => user.active);
console.log(activeUsers); // [{ name: "Alice", active: true }, { name: "Carol", active: true }]
```

**Case 4: Filtering Strings by Length or Content**

```javascript
const words = ["apple", "bat", "carrot", "dog"];
const longWords = words.filter((word) => word.length > 3);
console.log(longWords); // ["apple", "carrot"]

const containsA = words.filter((word) => word.includes("a"));
console.log(containsA); // ["apple", "carrot"]
```

**Case 5: Filtering Unique Values (Remove Duplicates)**

```javascript
const nums = [1, 2, 2, 3, 4, 4, 5];
const unique = nums.filter((num, idx, arr) => arr.indexOf(num) === idx);
console.log(unique); // [1, 2, 3, 4, 5]
```

**Case 6: Filtering with Index or Array Arguments**

```javascript
const numbers = [10, 20, 30, 40, 50];
const everyOther = numbers.filter((num, idx) => idx % 2 === 0);
console.log(everyOther); // [10, 30, 50]
```

**Case 7: Filtering Falsy Values (Truthy Filter)**

```javascript
const mixed = [0, "hello", false, "", 42, null, undefined];
const truthy = mixed.filter(Boolean);
console.log(truthy); // ["hello", 42]
```

**Case 8: Filtering Nested Arrays**

```javascript
const arrs = [[1], [], [2, 3], [], [4]];
const nonEmpty = arrs.filter((subArr) => subArr.length > 0);
console.log(nonEmpty); // [[1], [2, 3], [4]]
```

**Case 9: Filtering by Custom Condition**

```javascript
const ages = [12, 17, 19, 24, 15];
const adults = ages.filter((age) => age >= 18);
console.log(adults); // [19, 24]
```

**Key Points:**

- `filter()` always returns a new array
- Callback receives (element, index, array)
- Use for selection, removal, or transformation based on condition

---

## Functions

### Function Declaration

```javascript
function sum(a, b) {
  return a + b;
}
```

### Function Expression

```javascript
var sum = function (a, b) {
  return a + b;
};
```

### Arrow Functions (ES6)

```javascript
const sum = (a, b) => a + b;
```

### Function Parameters vs Arguments

- **Parameters**: Names in function definition
- **Arguments**: Actual values passed to function

### Default Parameters (ES6)

```javascript
function multiply(a, b = 5) {
  return a * b;
}
```

---

## Arrays

### Array Fundamentals

**Key Concepts:**

- **Iterable**: Object where you can use the for-of loop
- **Array-like object**: Any object with length property and uses indexes to access items
- **Arrays as Objects**: Arrays in JavaScript are a specific type of object that has numeric keys (indices) and a length property
- **typeof Operator**: The typeof operator returns "object" for both arrays and regular objects

**Definition**: JavaScript Array is a data structure that allows you to store and organize multiple values within a single variable. It is a versatile and dynamic object that can hold various data types, including numbers, strings, objects, and even other arrays. Arrays in JavaScript are zero-indexed.

### Creating Arrays

**Method 1: Array Constructor**

```javascript
let fruits = new Array("apple", "orange", "banana");
console.log(fruits); // ['apple', 'orange', 'banana']
```

**Method 2: Array Literal (Recommended)**

```javascript
let fruits = ["apple", "orange", "banana"];
console.log(fruits); // ['apple', 'orange', 'banana']

// Creating empty array
let arr = [];
console.log(typeof arr); // "object"
```

### Accessing and Modifying Elements

**Accessing Elements:**

```javascript
let fruits = ["apple", "orange", "banana"];
console.log(fruits[0]); // "apple"
console.log(fruits[2]); // "banana"
console.log(fruits[3]); // undefined (out of bounds)
```

**Modifying Elements:**

```javascript
let fruits = ["apple", "orange", "banana"];
fruits[2] = "mango";
console.log(fruits); // ["apple", "orange", "mango"]
```

### Array Access Errors and Edge Cases

**Understanding Your Example:**

```javascript
let arr = ["xyz", "abc", 1];
console.log(arr); // ["xyz", "abc", 1] - ✅ This works perfectly
```

**When Array Access Causes Errors:**

**1. Accessing Out-of-Bounds Indices (No Error, Returns `undefined`):**

```javascript
let arr = ["xyz", "abc", 1];
console.log(arr[5]); // undefined (not an error!)
console.log(arr[-1]); // undefined (negative indices don't work like Python)
console.log(arr[100]); // undefined
```

**2. Syntax Errors - Missing Semicolons:**

```javascript
// ❌ Potential issue: Missing semicolon can cause problems
let arr = ["xyz", "abc", 1]; // Missing semicolon
console.log(arr); // This might work, but it's not good practice

// ✅ Better practice: Always use semicolons
let arr = ["xyz", "abc", 1];
console.log(arr);
```

**3. TypeError - Calling Array Methods on Non-Arrays:**

```javascript
// ❌ This will cause TypeError
let notAnArray = null;
console.log(notAnArray.push("item")); // TypeError: Cannot read property 'push' of null

let alsoNotArray = undefined;
console.log(alsoNotArray.length); // TypeError: Cannot read property 'length' of undefined
```

**4. ReferenceError - Accessing Undeclared Variables:**

```javascript
// ❌ ReferenceError
console.log(undeclaredArray); // ReferenceError: undeclaredArray is not defined

// ❌ Using array before declaration (with let/const)
console.log(myArr); // ReferenceError: Cannot access 'myArr' before initialization
let myArr = [1, 2, 3];
```

**5. Common Array Access Mistakes:**

**Wrong Property Access:**

```javascript
let arr = ["xyz", "abc", 1];

// ❌ Wrong way to access array elements
console.log(arr."0"); // SyntaxError: Unexpected string
console.log(arr.xyz); // undefined (treats 'xyz' as property name, not index)

// ✅ Correct ways
console.log(arr[0]); // "xyz"
console.log(arr["0"]); // "xyz" (also works)
```

**Method Call Errors:**

```javascript
let arr = ["xyz", "abc", 1];

// ❌ Calling non-existent methods
console.log(arr.size()); // TypeError: arr.size is not a function

// ✅ Correct property/method
console.log(arr.length); // 3 (property, not method)
console.log(arr.push("new item")); // 4 (returns new length)
```

**6. Safe Array Access Patterns:**

**Using Optional Chaining (ES2020):**

```javascript
let arr = ["xyz", "abc", 1];
let possiblyNull = null;

// ✅ Safe access
console.log(arr?.[0]); // "xyz"
console.log(possiblyNull?.[0]); // undefined (no error)
console.log(possiblyNull?.length); // undefined (no error)
```

**Checking Array Existence:**

```javascript
// ✅ Safe array access
function safeArrayAccess(arr, index) {
  if (Array.isArray(arr) && index >= 0 && index < arr.length) {
    return arr[index];
  }
  return undefined;
}

console.log(safeArrayAccess(["xyz", "abc", 1], 0)); // "xyz"
console.log(safeArrayAccess(null, 0)); // undefined
console.log(safeArrayAccess(["xyz", "abc", 1], 10)); // undefined
```

**7. Array Destructuring Errors:**

```javascript
let arr = ["xyz", "abc", 1];

// ❌ Destructuring non-iterable
let notArray = null;
let [first] = notArray; // TypeError: notArray is not iterable

// ✅ Safe destructuring with default values
let [first = "default", second = "default"] = arr || [];
console.log(first); // "xyz"

// ✅ Destructuring with more variables than elements (no error)
let [a, b, c, d, e] = arr;
console.log(a); // "xyz"
console.log(e); // undefined (no error)
```

**8. Real-World Error Prevention:**

**Input Validation:**

```javascript
function processArray(inputArray) {
  // ✅ Always validate input
  if (!Array.isArray(inputArray)) {
    console.error("Expected an array, got:", typeof inputArray);
    return;
  }

  if (inputArray.length === 0) {
    console.warn("Array is empty");
    return;
  }

  // Safe to process
  inputArray.forEach((item, index) => {
    console.log(`Item ${index}: ${item}`);
  });
}

// Usage
processArray(["xyz", "abc", 1]); // Works fine
processArray(null); // Error message, no crash
processArray([]); // Warning message, no crash
```

**Key Takeaways:**

- JavaScript arrays don't throw errors for out-of-bounds access (returns `undefined`)
- Most array errors come from trying to use array methods on non-arrays
- Always validate that variables are arrays before using array methods
- Use optional chaining (`?.`) for safer property access
- Include semicolons to avoid potential parsing issues

### Code Challenges to Practice

1. **FizzBuzz**: Print numbers 1-100, but "Fizz" for multiples of 3, "Buzz" for 5, "FizzBuzz" for both
2. **Palindrome checker**: Check if a string reads the same forwards and backwards
3. **Array manipulation**: Find duplicates, remove duplicates, flatten nested arrays
4. **Object manipulation**: Deep clone objects, merge objects
5. **String manipulation**: Reverse strings, count characters, find anagrams
6. **Algorithm challenges**: Sorting, searching, recursion problems

### Best Practices

1. **Use strict mode**: `'use strict';`
2. **Use meaningful variable names**
3. **Prefer `const` over `let`, and `let` over `var`**
4. **Use arrow functions for callbacks**
5. **Handle errors properly with try-catch**
6. **Write modular, reusable code**
7. **Comment your code appropriately**
8. **Use modern ES6+ features**

---

## Additional Resources

- **MDN JavaScript Documentation**: Comprehensive reference
- **JavaScript.info**: Modern JavaScript tutorial
- **You Don't Know JS**: Book series for deep understanding
- **Practice Platforms**: LeetCode, HackerRank, Codewars
- **Interview Prep**: InterviewBit, GeeksforGeeks

---

_Happy Coding! 🚀_

---

**Note**: This guide covers fundamental to advanced JavaScript concepts. Regular practice and building projects will help solidify these concepts for interviews and real-world development.

---

const arr = [40, 10, 30, 20];

// Step 1: Decorate (map to objects with value and index)
const decorated = arr.map((value, index) => ({ value, index }));

// Step 2: Sort by value
decorated.sort((a, b) => a.value - b.value);

// Step 3: Undecorate (map back to values)
const sorted = decorated.map(item => item.value);

console.log(sorted); // [10, 20, 30, 40]
"# javascript" 
"# javascript" 
"# javascript" 
