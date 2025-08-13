---
# 📜 JavaScript Strings – Interview Preparation Notes

Strings in JavaScript are a **fundamental data type** representing a sequence of characters.
They can be created using **single quotes (' ')**, **double quotes (" ")**, or **template literals (` `)**.
---

## **1. Basic String Creation**

```js
const str1 = "Hello";
const str2 = "World";
const str3 = `Hello World`; // Template Literal
```

**Note:** In JavaScript, single and double quotes behave the same.

---

## **2. String Property**

- **`length`** → Returns total number of characters (including spaces).

```js
const str = "Hello, World!";
console.log(str.length); // 13
```

---

## **3. Escape Characters**

Used to include special characters in strings:

| Code | Outputs | Description  |
| ---- | ------- | ------------ |
| `\'` | `'`     | Single quote |
| `\"` | `"`     | Double quote |
| `\\` | `\`     | Backslash    |

Example:

```js
let text = "My name is 'Thapa' & I am a \"Full Stack\" Developer.";
console.log(text);
```

---

## **4. String Search Methods**

### **a) `indexOf()`**

- Returns first index of a match; **case-sensitive**.

```js
let text = "Vinod Thapa";
console.log(text.indexOf("Thapa")); // 6
console.log(text.indexOf("thapa")); // -1
```

### **b) `lastIndexOf()`**

- Finds last occurrence of a string.

```js
let text = "Hello JS, JS is great";
console.log(text.lastIndexOf("JS")); // 10
console.log(text.lastIndexOf("JS", 8)); // 6
```

### **c) `search()`**

- Supports **RegEx**
- No second position parameter.

```js
let text = "Hello JavaScript";
console.log(text.search(/javascript/i)); // 6
```

> The `i` in `/Javascript/i` is a **regular expression flag** for **case-insensitive matching** in JavaScript. By default, `.search()` is case-sensitive. The `i` flag tells JavaScript to ignore case differences, so `/Javascript/i` matches `"JavaScript"`, `"JAVASCRIPT"`, `"javascript"`, etc. This makes your search flexible and user-friendly.
>
> **References:** > [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/search), [W3Schools](https://www.w3schools.com/js/js_string_search.asp), [TutorialsPoint](https://www.tutorialspoint.com/what-is-the-importance-of-i-flag-in-javascript), [JavaScript.info](https://javascript.info/regexp-introduction)

### **d) `match()`**

- Returns an array of matches or `null`.

```js
let text = "Hello JavaScript JavaScript";
console.log(text.match(/JavaScript/)); // ["JavaScript", index: 6, input: ..., groups: undefined] (returns first match as array-like object)
console.log(text.match(/JavaScript/g)); // ["JavaScript", "JavaScript"] (returns all matches as array)
```

```js
let text3 = "Hello JavaScript, welcome to our world best JavaScript course";
let result = text3.search(/Javascript/i); // Finds "JavaScript" regardless of case  (upper/lower doesn`t matter)
console.log(result); // 6
```

```js
let text = "Hello JavaScript JAVASCRIPT javascript JaVaScRiPt";
// Case 1: No flags (case-sensitive, first match only)
console.log(text.match(/JavaScript/)); // ["JavaScript"]

// Case 2: Global flag only (case-sensitive, all exact matches)
console.log(text.match(/JavaScript/g)); // ["JavaScript"]

// Case 3: Case-insensitive flag only (first match, any case)
console.log(text.match(/JavaScript/i)); // ["JavaScript"]

// Case 4: Global + case-insensitive (all matches, any case)
console.log(text.match(/JavaScript/gi)); // ["JavaScript", "JAVASCRIPT", "javascript", "JaVaScRiPt"]
```

### **e) `matchAll()`**

- Returns an **iterator** of matches with details.

```js
let matches = "JS JS".matchAll(/JS/g);
console.log([...matches]);
```

```js
let text11 =
  "Hello JavaScript JAVASCRIPT javascript JaVaScRiPt, welcome to our world best JavaScript course";

// Case 1: matchAll with string (case-sensitive, global)
let matchResult1 = text11.matchAll("JavaScript");
console.log([...matchResult1]); // Only exact case matches

// Case 2: matchAll with regex, global only (case-sensitive)
let matchResult2 = text11.matchAll(/JavaScript/g);
console.log([...matchResult2]); // Only exact case matches

// Case 3: matchAll with regex, global + case-insensitive
let matchResult3 = text11.matchAll(/JavaScript/gi);
console.log([...matchResult3]); // All case variations matched

// Case 4: matchAll with regex, case-insensitive only (no 'g' flag)
// Throws error: matchAll requires 'g' flag
// let matchResult4 = text11.matchAll(/JavaScript/i); // ❌
// console.log([...matchResult4]);
```

> **Note:** matchAll always expects a global search (with 'g' flag) if using regex. If you omit 'g', it will throw an error.

```js
let text11 =
  "Hello JavaScript JAVASCRIPT javascript JaVaScRiPt, welcome to our world best JavaScript course";
let matchResult3 = text11.matchAll(/JavaScript/gi);

for (let item of matchResult3) {
  // item[0]: matched substring
  // item.index: index of match
  // item.input: original string
  // item.groups: undefined (unless using named groups)
  console.log(item);
  /*
    Example output:
    [ 'JavaScript', index: 6, input: 'Hello JavaScript JAVASCRIPT javascript JaVaScRiPt, welcome to our world best JavaScript course', groups: undefined ]
    [ 'JAVASCRIPT', index: 19, ... ]
    [ 'javascript', index: 30, ... ]
    [ 'JaVaScRiPt', index: 41, ... ]
    [ 'JavaScript', index: 74, ... ]
  */
}
```

```js
let text11 =
  "Hello JavaScript JAVASCRIPT javascript JaVaScRiPt, welcome to our world best JavaScript course";
let matchResult3 = text11.matchAll(/JavaScript/gi);

// Output: matched substring
for (let item of matchResult3) {
  console.log(item[0]);
  // Output:
  // JavaScript
  // JAVASCRIPT
  // javascript
  // JaVaScRiPt
  // JavaScript
}

// To get the index of each match, recreate the iterator:
matchResult3 = text11.matchAll(/JavaScript/gi);
for (let item of matchResult3) {
  console.log(item.index);
  // Output:
  // 6
  // 19
  // 30
  // 41
  // 74
}

// To get only the index using destructuring:
matchResult3 = text11.matchAll(/JavaScript/gi);
for (let { index } of matchResult3) {
  console.log(index);
  // Output:
  // 6
  // 19
  // 30
  // 41
  // 74
}
```

### **f) `includes()`**

- Case-sensitive string check.

```js
console.log("Hello".includes("ell")); // true
```

```js
//? includes(): Returns true if the string contains the specified value, and false otherwise.
let text = "Hello JavaScript, welcome to our world best JavaScript course";
let includeResult1 = text.includes("JavaScript"); // true
let includeResult2 = text.includes("javascript"); // false (case-sensitive)
let includeResult3 = text.includes("J"); // true
console.log(includeResult1); // true
console.log(includeResult2); // false
console.log(includeResult3); // true

// Note: includes() is case sensitive. includes() is an ES6 feature.
// You cannot use a regular expression with includes().
// text.includes(/java/i); // ❌ TypeError: First argument to includes must be a string
```

### **g) `startsWith()` / `endsWith()`**

```js
let text = "Hello JavaScript";
console.log(text.startsWith("Hello")); // true
console.log(text.endsWith("Script")); // true
```

---

## **5. Extracting String Parts**

### **slice(start, end)**

```js
let text = "Hello JavaScript";
console.log(text.slice(6)); // JavaScript
console.log(text.slice(6, 10)); // Java
```

### **substring(start, end)**

- Negative indices are treated as `0`.

```js
console.log(text.substring(6, 10)); // Java
```

---

## **6. Extracting Characters**

### **charAt(index)**

```js
console.log("Hello".charAt(1)); // e
```

### **charCodeAt(index)**

- Returns UTF-16 code.

```js
console.log("A".charCodeAt(0)); // 65
```

### **at(index)** – ES2022

- Returns the character at the specified index. Supports negative indices (from end).

```js
let str = "Hello JavaScript";
console.log(str.at(0)); // "H" (first character)
console.log(str.at(4)); // "o" (5th character)
console.log(str.at(-1)); // "t" (last character)
console.log(str.at(-3)); // "i" (third from end)
console.log(str.at(str.length - 1)); // "t" (last character, positive index)
console.log(str.at(100)); // undefined (out of bounds)
console.log(str.at(-100)); // undefined (out of bounds)
console.log("".at(0)); // undefined (empty string)
```

---

## **7. Replacing Content**

### **replace()**

- Case-sensitive.

```js
console.log("Hello World".replace("World", "JS"));
```

### **Case-insensitive replace**

```js
let str = "World world";
console.log(str.replace(/world/i, "JS")); // Only first match
console.log(str.replace(/world/gi, "JS")); // All matches
```

---

## **8. Other Useful Methods**

### `toUpperCase()` / `toLowerCase()`

```js
console.log("js".toUpperCase()); // JS
```

### `trim()` – Removes whitespace

```js
let s = "   Hello   ";
console.log(s.trim()); // "Hello"
```

### 4. `trim()` – Removes whitespace from both ends

Removes all leading and trailing whitespace characters (spaces, tabs, newlines) from a string. Does not affect internal spaces.

```js
let str1 = "   Hello World   ";
console.log(str1.trim()); // "Hello World"

let str2 = "\n\t  JavaScript   \n";
console.log(str2.trim()); // "JavaScript"

let str3 = "NoSpaces";
console.log(str3.trim()); // "NoSpaces"

let str4 = "   ";
console.log(str4.trim()); // "" (empty string)

let str5 = "  a b c  ";
console.log(str5.trim()); // "a b c"

let str6 = "\t\n  abc  \n\t";
console.log(str6.trim()); // "abc"

// Edge cases
console.log("".trim()); // "" (empty string)
console.log("   ".trim()); // "" (only spaces)
console.log("\n\t".trim()); // "" (only whitespace chars)
```

// trim() does not modify the original string (strings are immutable)
let s = " Hello ";
s.trim();
console.log(s); // " Hello "

// Interview tip: Use trim() to clean user input before validation or storage.

### `split()` – Converts string to array

```js
let fruits = "apple,banana,orange";
console.log(fruits.split(",")); // ["apple","banana","orange"]
```

### 5. `split(separator, limit)` – Converts string to array

Splits a string into an array of substrings using the specified separator. Optionally, you can limit the number of splits.

````js
let str1 = "apple,banana,orange";
console.log(str1.split(",")); // ["apple", "banana", "orange"]

let str2 = "a b c d e";
console.log(str2.split(" ")); // ["a", "b", "c", "d", "e"]

let str3 = "one-two-three";
console.log(str3.split("-")); // ["one", "two", "three"]

let str4 = "a,b,c,d,e";
console.log(str4.split(",", 3)); // ["a", "b", "c"] (limit to 3)

let str5 = "abc";
console.log(str5.split("")); // ["a", "b", "c"] (split into characters)

let str6 = "apple,banana,orange";
console.log(str6.split("|")); // ["apple,banana,orange"] (separator not found)

let str7 = "";
console.log(str7.split(",")); // [""] (empty string)

let str8 = "a,,b,,c";
console.log(str8.split(",")); // ["a", "", "b", "", "c"] (empty substrings)

let str9 = "a b c";
console.log(str9.split()); // ["a b c"] (no separator)

// Edge cases
console.log("abc".split("", 2)); // ["a", "b"] (limit to 2)
console.log("a b c".split(" ", 0)); // [] (limit 0 returns empty array)
console.log("a b c".split(" ", 1)); // ["a"] (limit 1)

// Interview tip: Use split() to convert CSV strings to arrays, or to break up user input for processing.

---

## **9. Interview Questions**

### **1. Print letters a–z**

```js
for (let i = 97; i <= 122; i++) {
  console.log(String.fromCharCode(i));
}
````

### **2. Count vowels in a string**

```js
const countVowels = (str) => {
  const vowels = "aeiou";
  let count = 0;
  for (let ch of str.toLowerCase()) {
    if (vowels.includes(ch)) count++;
  }
  return count;
};
console.log(countVowels("Hello World"));
```

### **3. Check if all vowels are present**

```js
const allVowelsPresent = (str) => {
  const vowels = "aeiou";
  return [...vowels].every((v) => str.includes(v));
};
console.log(allVowelsPresent("education is awesome"));
```

### **4. Pangram Checker**

```js
const pangramChecker = (str) => {
  const letters = str
    .toLowerCase()
    .split("")
    .filter((c) => c >= "a" && c <= "z");
  return new Set(letters).size === 26;
};
console.log(pangramChecker("The quick brown fox jumps over the lazy dog"));
```

---

## **🔑 Key Takeaways for Interviews**

- Understand **case sensitivity** in search methods.
- Know differences between **slice vs substring**.
- `includes()` is simpler than using `indexOf()`.
- Regular expressions give **flexibility** for searching/replacing.
- `charAt()` vs `at()` → `at()` supports **negative indexing**.
- String methods **do not modify original strings** (strings are immutable in JS).

---

## 📊 **String Search & Extract Methods – Quick Comparison**

| Method          | Purpose                                | Case Sensitive       | Supports RegEx? | Accepts Start Position? | Allows Negative Index? | Returns        |
| --------------- | -------------------------------------- | -------------------- | --------------- | ----------------------- | ---------------------- | -------------- |
| `indexOf()`     | Find first occurrence of substring     | ✅                   | ❌              | ✅ (second arg)         | ❌                     | Index (or -1)  |
| `lastIndexOf()` | Find last occurrence of substring      | ✅                   | ❌              | ✅ (second arg)         | ❌                     | Index (or -1)  |
| `search()`      | Find first match using pattern         | ✅ (unless `i` flag) | ✅              | ❌                      | ❌                     | Index (or -1)  |
| `includes()`    | Check if substring exists              | ✅                   | ❌              | ❌                      | ❌                     | Boolean        |
| `startsWith()`  | Check if string starts with target     | ✅                   | ❌              | ✅ (position)           | ❌                     | Boolean        |
| `endsWith()`    | Check if string ends with target       | ✅                   | ❌              | ✅ (length)             | ❌                     | Boolean        |
| `match()`       | Get array of matches                   | ✅ (unless `i` flag) | ✅              | ❌                      | ❌                     | Array / `null` |
| `matchAll()`    | Get iterator of all matches            | ✅ (unless `i` flag) | ✅              | ❌                      | ❌                     | Iterator       |
| `slice()`       | Extract substring (start, end)         | N/A                  | ❌              | ✅                      | ✅                     | New String     |
| `substring()`   | Extract substring (start, end)         | N/A                  | ❌              | ✅                      | ❌ (negatives → 0)     | New String     |
| `charAt()`      | Get char at index                      | N/A                  | ❌              | ✅                      | ❌                     | String (char)  |
| `charCodeAt()`  | Get UTF-16 code at index               | N/A                  | ❌              | ✅                      | ❌                     | Number         |
| `at()` (ES2022) | Get char at index (supports negatives) | N/A                  | ❌              | ✅                      | ✅                     | String (char)  |

---

### 🔹 **Tips for Remembering Quickly**

1. **Need RegEx?** → Use `search`, `match`, or `matchAll`.
2. **Only Boolean Result Wanted?** → Use `includes()`, `startsWith()`, or `endsWith()`.
3. **Position Search?** → Use `indexOf()` or `lastIndexOf()` (not `search()`).
4. **Extraction with Negative Index?** → Use `slice()` or `at()`.
5. **Immutable Strings** → None of these change the original string.

---

## String Extraction and Replacement Methods – All Cases

### 1. `slice(start, end)`

Extracts a section of a string and returns it as a new string. Supports negative indices.

```js
let str = "Hello JavaScript";
console.log(str.slice(6)); // "JavaScript" (from index 6 to end)
console.log(str.slice(6, 10)); // "Java" (from index 6 to 9)
console.log(str.slice(-10)); // "JavaScript" (last 10 chars)
console.log(str.slice(-10, -6)); // "Java" (from -10 to -7)
console.log(str.slice(0, 5)); // "Hello"
console.log(str.slice(0, 0)); // "" (empty string)
console.log(str.slice(20)); // "" (out of bounds)
```

### 2. `substring(start, end)`

Similar to `slice`, but negative indices are treated as 0. Swaps start/end if start > end.

```js
let str = "Hello JavaScript";
console.log(str.substring(6)); // "JavaScript" (from index 6 to end)
console.log(str.substring(6, 10)); // "Java" (from index 6 to 9)
console.log(str.substring(-10, 5)); // "Hello" (negative becomes 0)
console.log(str.substring(10, 6)); // "Java" (swaps indices)
console.log(str.substring(0, 5)); // "Hello"
console.log(str.substring(0, 0)); // "" (empty string)
console.log(str.substring(20)); // "" (out of bounds)
```

### 3. `replace(searchValue, replaceValue)`

Replaces the first occurrence of `searchValue` with `replaceValue`. Supports strings and regex.

```js
let str = "Hello JavaScript JavaScript";
console.log(str.replace("JavaScript", "JS")); // "Hello JS JavaScript" (first only)
console.log(str.replace(/JavaScript/, "JS")); // "Hello JS JavaScript" (first only)
console.log(str.replace(/JavaScript/g, "JS")); // "Hello JS JS" (all occurrences)
console.log(str.replace(/javascript/i, "JS")); // "Hello JS JavaScript" (case-insensitive, first only)
console.log(str.replace(/javascript/gi, "JS")); // "Hello JS JS" (case-insensitive, all)
console.log("abcabc".replace("a", "x")); // "xbcabc" (first only)
console.log("abcabc".replace(/a/g, "x")); // "xbcxbc" (all)
console.log("Hello".replace("z", "X")); // "Hello" (no match)
```

---

## Case-Insensitive Search with the 'i' Flag in RegExp

The `i` flag in `/Javascript/i` is a regular expression flag for **case-insensitive matching** in JavaScript.

- By default, the `.search()` method is **case-sensitive**: it only matches "Javascript" if the capitalization matches exactly.
- The **`i` flag** tells JavaScript to **ignore case differences**. So, `/Javascript/i` matches "JavaScript", "JAVASCRIPT", "javascript"`, etc.

**Example:**

```js
let text = "Hello JavaScript, welcome to our world best JavaScript course";
console.log(text.search(/javascript/i)); // 6
```

> The `i` flag makes your search flexible by matching letters regardless of upper/lower case, which is very useful for user input.

**References:**

- [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/search)
- [W3Schools](https://www.w3schools.com/js/js_string_search.asp)
- [TutorialsPoint](https://www.tutorialspoint.com/what-is-the-importance-of-i-flag-in-javascript)
- [JavaScript.info](https://javascript.info/regexp-introduction)

---
