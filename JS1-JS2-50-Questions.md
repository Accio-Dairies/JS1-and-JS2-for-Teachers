# 🎯 JS1 & JS2 - 50 Question Practice Set

## For Complete Mastery of JavaScript Fundamentals

---

## 📊 Question Distribution

| Category | Questions | Concept Coverage |
|----------|-----------|------------------|
| **Basics & Type Coercion** | 1-8 | Variables, operators, typeof, NaN, coercion traps |
| **Conditions & Logic** | 9-14 | if/else, switch, logical operators, edge cases |
| **Loops** | 15-20 | for, while, nested loops, break/continue |
| **Strings** | 21-28 | Methods, manipulation, implement built-ins |
| **Arrays** | 29-38 | Methods, iteration, searching, manipulation |
| **Objects** | 39-44 | Properties, methods, nested objects |
| **Set & Map** | 45-47 | Unique values, frequency counting |
| **Recursion** | 48-50 | Base cases, recursive thinking |

---

# 📝 SECTION 1: Basics & Type Coercion (8 Questions)

---

## Question 1: Variable Swap Without Third Variable ⭐
**Difficulty:** Easy | **Time:** 5 mins

### Problem
Swap two variables `a` and `b` without using a third variable.

### Function Signature
```javascript
function swap(a, b) {
  // Your code here
  return [a, b]; // Return swapped values
}
```

### Test Cases
```javascript
swap(5, 10)     // → [10, 5]
swap(-3, 7)     // → [7, -3]
swap(0, 100)    // → [100, 0]
```

### Edge Cases to Consider
- What if both values are same?
- What about negative numbers?

### Expected Solution Concepts
- Arithmetic method: `a = a + b; b = a - b; a = a - b;`
- XOR method: `a = a ^ b; b = a ^ b; a = a ^ b;`
- ES6 destructuring: `[a, b] = [b, a]`

---

## Question 2: Implement Your Own `typeof` ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Problem
Create a function `myTypeof` that returns the type of a value, but with better handling than native `typeof`.

### Function Signature
```javascript
function myTypeof(value) {
  // Your code here
  // Should distinguish between: 
  // 'null', 'array', 'object', 'function', 'undefined', 
  // 'string', 'number', 'boolean', 'symbol', 'bigint'
}
```

### Test Cases
```javascript
myTypeof(null)           // → 'null' (not 'object'!)
myTypeof([1, 2, 3])      // → 'array' (not 'object'!)
myTypeof({a: 1})         // → 'object'
myTypeof(() => {})       // → 'function'
myTypeof(undefined)      // → 'undefined'
myTypeof(42)             // → 'number'
myTypeof('hello')        // → 'string'
myTypeof(true)           // → 'boolean'
myTypeof(Symbol('x'))    // → 'symbol'
myTypeof(BigInt(10))     // → 'bigint'
myTypeof(NaN)            // → 'number' (this is correct!)
```

### 🚨 Tricky Part
- `typeof null` returns `'object'` (JavaScript bug!)
- `typeof []` returns `'object'` (arrays are objects)
- `typeof NaN` returns `'number'` (NaN is a number type)

### Hint
Use `Array.isArray()` and check for `null` explicitly.

---

## Question 3: Return Type of `toFixed()` ⭐⭐
**Difficulty:** Medium | **Time:** 8 mins

### Problem
What does `toFixed()` return? Create a function that uses `toFixed()` correctly and handles the type conversion.

### Part A: Predict the Output
```javascript
let num = 3.14159;
let result = num.toFixed(2);
console.log(result);        // What is printed?
console.log(typeof result); // What type is it?
console.log(result + 1);    // What is this?
```

### Part B: Implement `safeToFixed`
```javascript
function safeToFixed(number, decimals) {
  // Return a NUMBER (not string) rounded to given decimals
  // Handle edge cases
}
```

### Test Cases
```javascript
safeToFixed(3.14159, 2)    // → 3.14 (number, not "3.14")
safeToFixed(3.145, 2)      // → 3.15 (rounds up)
safeToFixed(3, 2)          // → 3.00? or 3? Decide!
safeToFixed(-3.14159, 2)   // → -3.14
safeToFixed(NaN, 2)        // → NaN
safeToFixed(Infinity, 2)   // → Infinity
```

### 🚨 Key Insight
**`toFixed()` returns a STRING, not a number!**
```javascript
(3.14).toFixed(2) + 1  // → "3.141" (string concatenation!)
```

---

## Question 4: Implement Your Own `Number()` ⭐⭐⭐
**Difficulty:** Hard | **Time:** 15 mins

### Problem
Create `myNumber()` that converts values to numbers like the built-in `Number()`.

### Function Signature
```javascript
function myNumber(value) {
  // Convert value to number
  // Handle all edge cases
}
```

### Test Cases
```javascript
myNumber("42")          // → 42
myNumber("3.14")        // → 3.14
myNumber("  42  ")      // → 42 (trims whitespace)
myNumber("")            // → 0
myNumber("   ")         // → 0
myNumber("42abc")       // → NaN
myNumber("abc")         // → NaN
myNumber(true)          // → 1
myNumber(false)         // → 0
myNumber(null)          // → 0
myNumber(undefined)     // → NaN
myNumber([])            // → 0
myNumber([5])           // → 5
myNumber([1, 2])        // → NaN
myNumber({})            // → NaN
```

### 🚨 Tricky Conversions
```javascript
Number("")        // → 0 (empty string is 0!)
Number("   ")     // → 0 (whitespace only is 0!)
Number(null)      // → 0
Number(undefined) // → NaN
Number([])        // → 0 (empty array!)
Number([5])       // → 5 (single element array!)
```

---

## Question 5: NaN Mysteries ⭐⭐
**Difficulty:** Medium | **Time:** 8 mins

### Part A: Predict Outputs
```javascript
console.log(NaN === NaN);           // ?
console.log(typeof NaN);            // ?
console.log(isNaN("hello"));        // ?
console.log(Number.isNaN("hello")); // ?
console.log(isNaN(undefined));      // ?
console.log(Number.isNaN(undefined)); // ?
```

### Part B: Implement `myIsNaN`
```javascript
function myIsNaN(value) {
  // Return true ONLY if value is actually NaN
  // Not just "not a number" in general sense
}
```

### Test Cases
```javascript
myIsNaN(NaN)        // → true
myIsNaN(5)          // → false
myIsNaN("hello")    // → false (it's a string, not NaN)
myIsNaN(undefined)  // → false
myIsNaN(null)       // → false
```

### 🚨 Key Insight
- `isNaN()` coerces first, then checks (legacy behavior)
- `Number.isNaN()` checks if value IS NaN (no coercion)
- NaN is the only value that is not equal to itself!

---

## Question 6: Floating Point Precision ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Problem
```javascript
console.log(0.1 + 0.2 === 0.3);  // false! Why?
```

Create a function to safely compare floating point numbers.

### Function Signature
```javascript
function floatEquals(a, b, precision = 0.0001) {
  // Return true if a and b are "equal" within precision
}
```

### Test Cases
```javascript
floatEquals(0.1 + 0.2, 0.3)     // → true
floatEquals(0.1 + 0.2, 0.30001) // → true (within default precision)
floatEquals(0.1 + 0.2, 0.31)    // → false
floatEquals(1.0, 1.0)           // → true
```

### Bonus: Implement `safeAdd` for currency
```javascript
function safeAdd(a, b) {
  // Add two decimal numbers accurately
  // Hint: Convert to integers, add, convert back
}

safeAdd(0.1, 0.2)  // → 0.3 (exactly!)
```

---

## Question 7: Truthy/Falsy Mastery ⭐
**Difficulty:** Easy | **Time:** 5 mins

### Part A: Predict which are falsy
```javascript
const values = [
  0, -0, "", " ", "0", "false",
  null, undefined, NaN, 
  [], {}, false, true
];

// For each: is it truthy or falsy?
```

### Part B: Count Truthy Values
```javascript
function countTruthy(arr) {
  // Return count of truthy values in array
}
```

### Test Cases
```javascript
countTruthy([0, 1, "", "hello", null, true])  // → 3
countTruthy([[], {}, "0"])                     // → 3 (all truthy!)
countTruthy([false, null, undefined, 0, ""])   // → 0
```

### 🚨 Tricky Truthy Values
```javascript
Boolean(" ")      // → true (space is truthy!)
Boolean("0")      // → true (string "0" is truthy!)
Boolean("false")  // → true (string "false" is truthy!)
Boolean([])       // → true (empty array is truthy!)
Boolean({})       // → true (empty object is truthy!)
```

---

## Question 8: Operator Precedence & Coercion ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Predict the Output
```javascript
console.log(1 + "2" + 3);           // ?
console.log(1 + 2 + "3");           // ?
console.log("1" - 2 + 3);           // ?
console.log("5" - - "3");           // ?
console.log([] + []);               // ?
console.log([] + {});               // ?
console.log({} + []);               // ?
console.log(true + true + true);    // ?
console.log("b" + "a" + + "a" + "a"); // ?
```

### Answers with Explanation
```javascript
1 + "2" + 3       // → "123" (1+"2"="12", "12"+3="123")
1 + 2 + "3"       // → "33" (1+2=3, 3+"3"="33")
"1" - 2 + 3       // → 2 (minus converts to number)
"5" - - "3"       // → 8 (double negative)
[] + []           // → "" (empty string)
[] + {}           // → "[object Object]"
{} + []           // → 0 or "[object Object]" (context dependent!)
true + true + true // → 3 (true converts to 1)
"b" + "a" + + "a" + "a" // → "baNaNa" (+"a" is NaN!)
```

---

# 📝 SECTION 2: Conditions & Logic (6 Questions)

---

## Question 9: Leap Year Checker ⭐
**Difficulty:** Easy | **Time:** 5 mins

### Problem
Determine if a year is a leap year.

### Rules
1. Divisible by 4 → leap year
2. BUT if divisible by 100 → NOT leap year
3. EXCEPT if divisible by 400 → leap year

### Function Signature
```javascript
function isLeapYear(year) {
  // Return true if leap year
}
```

### Test Cases
```javascript
isLeapYear(2024)  // → true (divisible by 4)
isLeapYear(1900)  // → false (divisible by 100, not 400)
isLeapYear(2000)  // → true (divisible by 400)
isLeapYear(2023)  // → false
```

---

## Question 10: Grade Calculator with Edge Cases ⭐⭐
**Difficulty:** Medium | **Time:** 8 mins

### Problem
Calculate grade based on marks with proper validation.

### Function Signature
```javascript
function getGrade(marks) {
  // Return grade string
  // Handle invalid inputs
}
```

### Grading Rules
- 90-100: "A+"
- 80-89: "A"
- 70-79: "B"
- 60-69: "C"
- 50-59: "D"
- 0-49: "F"
- Invalid: "Invalid"

### Test Cases
```javascript
getGrade(95)    // → "A+"
getGrade(85)    // → "A"
getGrade(50)    // → "D"
getGrade(49)    // → "F"
getGrade(100)   // → "A+"
getGrade(0)     // → "F"
getGrade(-5)    // → "Invalid"
getGrade(105)   // → "Invalid"
getGrade(NaN)   // → "Invalid"
getGrade("85")  // → "A" or "Invalid"? Define behavior!
```

---

## Question 11: FizzBuzz with a Twist ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Problem
Classic FizzBuzz but return the result for a single number.

### Function Signature
```javascript
function fizzBuzz(n) {
  // Return "Fizz", "Buzz", "FizzBuzz", or the number as string
}
```

### Test Cases
```javascript
fizzBuzz(3)   // → "Fizz"
fizzBuzz(5)   // → "Buzz"
fizzBuzz(15)  // → "FizzBuzz"
fizzBuzz(7)   // → "7"
fizzBuzz(0)   // → "FizzBuzz" (0 is divisible by everything!)
fizzBuzz(-15) // → "FizzBuzz"
```

### Extension: FizzBuzzBang
```javascript
// Also check divisibility by 7 → "Bang"
// Combinations: "FizzBang", "BuzzBang", "FizzBuzzBang"
fizzBuzzBang(105)  // → "FizzBuzzBang" (3×5×7)
```

---

## Question 12: Electricity Bill Calculator ⭐⭐
**Difficulty:** Medium | **Time:** 12 mins

### Problem
Calculate electricity bill based on tiered pricing.

### Pricing Rules
- First 50 units: ₹1/unit
- Next 100 units (51-150): ₹2/unit
- Next 100 units (151-250): ₹3/unit
- Above 250 units: ₹4/unit
- If bill > ₹150, add 20% surcharge

### Function Signature
```javascript
function calculateBill(units) {
  // Return total bill amount
}
```

### Test Cases
```javascript
calculateBill(30)   // → 30 (30 × 1)
calculateBill(100)  // → 150 (50×1 + 50×2)
calculateBill(200)  // → 400 (50×1 + 100×2 + 50×3) → +20% → 480
calculateBill(300)  // → 650 (50×1 + 100×2 + 100×3 + 50×4) → +20% → 780
calculateBill(0)    // → 0
```

---

## Question 13: Triangle Type Checker ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Problem
Given three sides, determine if valid triangle and its type.

### Function Signature
```javascript
function triangleType(a, b, c) {
  // Return: "Invalid", "Equilateral", "Isoceles", "Scalene"
  // Bonus: Also determine "Right", "Acute", "Obtuse"
}
```

### Validation Rule
Sum of any two sides must be greater than the third.

### Test Cases
```javascript
triangleType(3, 3, 3)   // → "Equilateral"
triangleType(3, 3, 4)   // → "Isoceles"
triangleType(3, 4, 5)   // → "Scalene" (also "Right"!)
triangleType(1, 1, 3)   // → "Invalid" (1+1 not > 3)
triangleType(0, 4, 5)   // → "Invalid"
triangleType(-3, 4, 5)  // → "Invalid"
```

---

## Question 14: Second Largest of Three Numbers ⭐
**Difficulty:** Easy | **Time:** 5 mins

### Problem
Find the second largest among three numbers.

### Function Signature
```javascript
function secondLargest(a, b, c) {
  // Return second largest
  // Handle duplicates!
}
```

### Test Cases
```javascript
secondLargest(5, 10, 3)   // → 5
secondLargest(10, 5, 3)   // → 5
secondLargest(5, 5, 5)    // → 5 (all same)
secondLargest(5, 5, 3)    // → 5 (two same, one different)
secondLargest(5, 3, 5)    // → 5
```

### 🚨 Edge Case
What if two numbers are the largest? e.g., `(10, 10, 5)` → second largest is `10` or `5`?

---

# 📝 SECTION 3: Loops (6 Questions)

---

## Question 15: Sum of Digits ⭐
**Difficulty:** Easy | **Time:** 5 mins

### Function Signature
```javascript
function sumOfDigits(n) {
  // Return sum of all digits
  // Handle negative numbers
}
```

### Test Cases
```javascript
sumOfDigits(123)    // → 6 (1+2+3)
sumOfDigits(9999)   // → 36
sumOfDigits(0)      // → 0
sumOfDigits(-123)   // → 6 (treat as positive)
```

---

## Question 16: Reverse a Number ⭐⭐
**Difficulty:** Medium | **Time:** 8 mins

### Function Signature
```javascript
function reverseNumber(n) {
  // Return reversed number
  // Handle negative numbers
  // Handle trailing zeros
}
```

### Test Cases
```javascript
reverseNumber(123)    // → 321
reverseNumber(1200)   // → 21 (not 0021)
reverseNumber(-123)   // → -321
reverseNumber(0)      // → 0
reverseNumber(5)      // → 5
```

---

## Question 17: Prime Number Checker ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Function Signature
```javascript
function isPrime(n) {
  // Return true if prime
  // Optimize: only check up to √n
}
```

### Test Cases
```javascript
isPrime(2)    // → true (smallest prime)
isPrime(17)   // → true
isPrime(1)    // → false (1 is NOT prime!)
isPrime(0)    // → false
isPrime(-5)   // → false
isPrime(4)    // → false
isPrime(97)   // → true
```

### 🚨 Edge Case
- 1 is NOT a prime number!
- 2 is the only even prime

---

## Question 18: Count Frequency of Digit ⭐⭐
**Difficulty:** Medium | **Time:** 8 mins

### Function Signature
```javascript
function countDigit(n, digit) {
  // Count occurrences of digit in number n
}
```

### Test Cases
```javascript
countDigit(122333, 3)  // → 3
countDigit(122333, 1)  // → 1
countDigit(122333, 5)  // → 0
countDigit(0, 0)       // → 1
countDigit(10001, 0)   // → 3
countDigit(-122, 2)    // → 2
```

---

## Question 19: Palindrome Number ⭐⭐
**Difficulty:** Medium | **Time:** 8 mins

### Function Signature
```javascript
function isPalindromeNumber(n) {
  // Return true if palindrome
  // WITHOUT converting to string!
}
```

### Test Cases
```javascript
isPalindromeNumber(121)    // → true
isPalindromeNumber(12321)  // → true
isPalindromeNumber(123)    // → false
isPalindromeNumber(-121)   // → false (negative can't be palindrome)
isPalindromeNumber(0)      // → true
isPalindromeNumber(10)     // → false
```

---

## Question 20: Pattern Printing - Diamond ⭐⭐⭐
**Difficulty:** Hard | **Time:** 15 mins

### Problem
Print a diamond pattern of given height (odd number).

### Function Signature
```javascript
function printDiamond(n) {
  // Print diamond of height n
  // Return array of strings for testing
}
```

### Example: `printDiamond(5)`
```
  *
 ***
*****
 ***
  *
```

### Test Cases
```javascript
printDiamond(5)
// ["  *", " ***", "*****", " ***", "  *"]

printDiamond(3)
// [" *", "***", " *"]
```

---

# 📝 SECTION 4: Strings (8 Questions)

---

## Question 21: Implement `String.prototype.trim()` ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Function Signature
```javascript
function myTrim(str) {
  // Remove leading and trailing whitespace
  // Don't use built-in trim()
}
```

### Test Cases
```javascript
myTrim("  hello  ")     // → "hello"
myTrim("hello")         // → "hello"
myTrim("   ")           // → ""
myTrim("")              // → ""
myTrim("\t\nhello\t\n") // → "hello"
myTrim("  hello world  ") // → "hello world"
```

---

## Question 22: Implement `String.prototype.repeat()` ⭐
**Difficulty:** Easy | **Time:** 5 mins

### Function Signature
```javascript
function myRepeat(str, count) {
  // Repeat string count times
  // Handle edge cases
}
```

### Test Cases
```javascript
myRepeat("abc", 3)   // → "abcabcabc"
myRepeat("abc", 0)   // → ""
myRepeat("abc", 1)   // → "abc"
myRepeat("", 5)      // → ""
myRepeat("a", -1)    // → "" or error?
```

---

## Question 23: Count Vowels and Consonants ⭐
**Difficulty:** Easy | **Time:** 8 mins

### Function Signature
```javascript
function countVowelsConsonants(str) {
  // Return { vowels: n, consonants: m }
  // Only count alphabets
}
```

### Test Cases
```javascript
countVowelsConsonants("hello")      // → { vowels: 2, consonants: 3 }
countVowelsConsonants("AEIOU")      // → { vowels: 5, consonants: 0 }
countVowelsConsonants("xyz")        // → { vowels: 0, consonants: 3 }
countVowelsConsonants("hello123!")  // → { vowels: 2, consonants: 3 }
countVowelsConsonants("")           // → { vowels: 0, consonants: 0 }
```

---

## Question 24: Palindrome String (Ignore Case & Spaces) ⭐⭐
**Difficulty:** Medium | **Time:** 8 mins

### Function Signature
```javascript
function isPalindromeString(str) {
  // Check if palindrome
  // Ignore case, spaces, and punctuation
}
```

### Test Cases
```javascript
isPalindromeString("madam")              // → true
isPalindromeString("Madam")              // → true
isPalindromeString("A man a plan a canal Panama")  // → true
isPalindromeString("race car")           // → true
isPalindromeString("hello")              // → false
isPalindromeString("")                   // → true
```

---

## Question 25: Reverse Words in a Sentence ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Function Signature
```javascript
function reverseWords(str) {
  // Reverse word order, not characters
  // Handle multiple spaces
}
```

### Test Cases
```javascript
reverseWords("hello world")        // → "world hello"
reverseWords("  hello   world  ")  // → "world hello" (clean extra spaces)
reverseWords("a")                  // → "a"
reverseWords("")                   // → ""
reverseWords("one two three")      // → "three two one"
```

---

## Question 26: Implement `String.prototype.split()` ⭐⭐⭐
**Difficulty:** Hard | **Time:** 15 mins

### Function Signature
```javascript
function mySplit(str, separator) {
  // Split string by separator
  // Return array of parts
}
```

### Test Cases
```javascript
mySplit("a,b,c", ",")       // → ["a", "b", "c"]
mySplit("hello", "")        // → ["h", "e", "l", "l", "o"]
mySplit("hello", "l")       // → ["he", "", "o"]
mySplit("hello", "x")       // → ["hello"]
mySplit("", ",")            // → [""]
mySplit("a,,b", ",")        // → ["a", "", "b"]
```

---

## Question 27: Anagram Checker ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Function Signature
```javascript
function areAnagrams(str1, str2) {
  // Return true if anagrams
  // Ignore case and spaces
}
```

### Test Cases
```javascript
areAnagrams("listen", "silent")     // → true
areAnagrams("Listen", "Silent")     // → true
areAnagrams("hello", "world")       // → false
areAnagrams("Astronomer", "Moon starer")  // → true
areAnagrams("", "")                 // → true
areAnagrams("aab", "aba")           // → true
areAnagrams("aab", "aaa")           // → false
```

---

## Question 28: Caesar Cipher ⭐⭐⭐
**Difficulty:** Hard | **Time:** 15 mins

### Function Signature
```javascript
function caesarCipher(str, shift) {
  // Shift each letter by 'shift' positions
  // Wrap around (z + 1 = a)
  // Keep case, ignore non-letters
}
```

### Test Cases
```javascript
caesarCipher("abc", 1)       // → "bcd"
caesarCipher("xyz", 3)       // → "abc"
caesarCipher("Hello, World!", 5)  // → "Mjqqt, Btwqi!"
caesarCipher("abc", -1)      // → "zab"
caesarCipher("ABC", 26)      // → "ABC" (full rotation)
```

---

# 📝 SECTION 5: Arrays (10 Questions)

---

## Question 29: Find Second Largest in Array ⭐⭐
**Difficulty:** Medium | **Time:** 8 mins

### Function Signature
```javascript
function secondLargest(arr) {
  // Return second largest element
  // Handle duplicates
  // One pass solution preferred!
}
```

### Test Cases
```javascript
secondLargest([3, 1, 4, 1, 5, 9])  // → 5
secondLargest([5, 5, 5])           // → -Infinity or undefined?
secondLargest([1, 2])              // → 1
secondLargest([2, 1])              // → 1
secondLargest([1])                 // → undefined
secondLargest([])                  // → undefined
```

---

## Question 30: Implement `Array.prototype.map()` ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Function Signature
```javascript
function myMap(arr, callback) {
  // Implement map functionality
  // callback receives (element, index, array)
}
```

### Test Cases
```javascript
myMap([1, 2, 3], x => x * 2)           // → [2, 4, 6]
myMap([1, 2, 3], (x, i) => x + i)      // → [1, 3, 5]
myMap([], x => x * 2)                   // → []
myMap(['a', 'b'], (x, i) => x + i)     // → ["a0", "b1"]
```

---

## Question 31: Implement `Array.prototype.filter()` ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Function Signature
```javascript
function myFilter(arr, callback) {
  // Implement filter functionality
}
```

### Test Cases
```javascript
myFilter([1, 2, 3, 4, 5], x => x % 2 === 0)  // → [2, 4]
myFilter([1, 2, 3], x => x > 5)               // → []
myFilter([], x => true)                        // → []
myFilter(['a', 'bb', 'ccc'], x => x.length > 1) // → ["bb", "ccc"]
```

---

## Question 32: Implement `Array.prototype.reduce()` ⭐⭐⭐
**Difficulty:** Hard | **Time:** 15 mins

### Function Signature
```javascript
function myReduce(arr, callback, initialValue) {
  // Implement reduce functionality
  // callback receives (accumulator, current, index, array)
}
```

### Test Cases
```javascript
myReduce([1, 2, 3], (acc, x) => acc + x, 0)      // → 6
myReduce([1, 2, 3], (acc, x) => acc + x)         // → 6 (no initial)
myReduce([1, 2, 3], (acc, x) => acc * x, 1)      // → 6
myReduce(['a', 'b', 'c'], (acc, x) => acc + x, '') // → "abc"
myReduce([], (acc, x) => acc + x, 0)              // → 0
myReduce([5], (acc, x) => acc + x)                // → 5
```

### 🚨 Edge Case
What happens with empty array and no initial value?

---

## Question 33: Remove Duplicates from Array ⭐⭐
**Difficulty:** Medium | **Time:** 8 mins

### Function Signature
```javascript
function removeDuplicates(arr) {
  // Return array with duplicates removed
  // Maintain original order
  // Try without using Set
}
```

### Test Cases
```javascript
removeDuplicates([1, 2, 2, 3, 3, 3])  // → [1, 2, 3]
removeDuplicates([1, 2, 3])           // → [1, 2, 3]
removeDuplicates([])                   // → []
removeDuplicates([1, 1, 1])           // → [1]
removeDuplicates(['a', 'b', 'a'])     // → ["a", "b"]
```

---

## Question 34: Rotate Array ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Function Signature
```javascript
function rotateArray(arr, k) {
  // Rotate array to the right by k positions
  // Handle k > arr.length
  // Don't create new array (in-place)
}
```

### Test Cases
```javascript
rotateArray([1, 2, 3, 4, 5], 2)  // → [4, 5, 1, 2, 3]
rotateArray([1, 2, 3], 1)        // → [3, 1, 2]
rotateArray([1, 2, 3], 3)        // → [1, 2, 3] (full rotation)
rotateArray([1, 2, 3], 4)        // → [3, 1, 2] (k > length)
rotateArray([], 5)               // → []
```

---

## Question 35: Find Missing Number ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Problem
Array contains n-1 numbers from 1 to n. Find missing number.

### Function Signature
```javascript
function findMissing(arr, n) {
  // Find the missing number from 1 to n
  // Try O(n) time, O(1) space
}
```

### Test Cases
```javascript
findMissing([1, 2, 4, 5], 5)     // → 3
findMissing([2, 3, 4, 5], 5)     // → 1
findMissing([1, 2, 3, 4], 5)     // → 5
findMissing([1], 2)              // → 2
findMissing([], 1)               // → 1
```

### Hint
Use math: Sum of 1 to n = n(n+1)/2

---

## Question 36: Two Sum Problem ⭐⭐
**Difficulty:** Medium | **Time:** 12 mins

### Problem
Find two numbers in array that add up to target.

### Function Signature
```javascript
function twoSum(arr, target) {
  // Return indices of two numbers
  // Return [-1, -1] if not found
}
```

### Test Cases
```javascript
twoSum([2, 7, 11, 15], 9)   // → [0, 1] (2 + 7 = 9)
twoSum([3, 2, 4], 6)        // → [1, 2]
twoSum([3, 3], 6)           // → [0, 1]
twoSum([1, 2, 3], 10)       // → [-1, -1]
```

---

## Question 37: Merge Two Sorted Arrays ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Function Signature
```javascript
function mergeSorted(arr1, arr2) {
  // Merge two sorted arrays into one sorted array
  // O(n+m) time complexity
}
```

### Test Cases
```javascript
mergeSorted([1, 3, 5], [2, 4, 6])    // → [1, 2, 3, 4, 5, 6]
mergeSorted([1, 2], [3, 4, 5, 6])    // → [1, 2, 3, 4, 5, 6]
mergeSorted([], [1, 2, 3])           // → [1, 2, 3]
mergeSorted([1], [1])                // → [1, 1]
```

---

## Question 38: Implement `Array.prototype.flat()` ⭐⭐⭐
**Difficulty:** Hard | **Time:** 15 mins

### Function Signature
```javascript
function myFlat(arr, depth = 1) {
  // Flatten array to specified depth
  // Use recursion
}
```

### Test Cases
```javascript
myFlat([1, [2, 3], 4])                    // → [1, 2, 3, 4]
myFlat([1, [2, [3, [4]]]], 1)             // → [1, 2, [3, [4]]]
myFlat([1, [2, [3, [4]]]], 2)             // → [1, 2, 3, [4]]
myFlat([1, [2, [3, [4]]]], Infinity)      // → [1, 2, 3, 4]
myFlat([1, 2, 3], 1)                       // → [1, 2, 3]
```

---

# 📝 SECTION 6: Objects (6 Questions)

---

## Question 39: Deep Clone Object ⭐⭐⭐
**Difficulty:** Hard | **Time:** 15 mins

### Function Signature
```javascript
function deepClone(obj) {
  // Create a deep copy of object
  // Handle nested objects and arrays
}
```

### Test Cases
```javascript
const original = { a: 1, b: { c: 2 } };
const clone = deepClone(original);
clone.b.c = 999;
console.log(original.b.c);  // → 2 (unchanged!)

deepClone({ arr: [1, [2, 3]] })  // nested arrays
deepClone(null)                  // → null
deepClone([1, 2, 3])            // → [1, 2, 3]
```

---

## Question 40: Object Key Counter ⭐⭐
**Difficulty:** Medium | **Time:** 8 mins

### Function Signature
```javascript
function countKeys(obj) {
  // Count all keys including nested objects
}
```

### Test Cases
```javascript
countKeys({ a: 1, b: 2 })                    // → 2
countKeys({ a: { b: { c: 1 } } })            // → 3
countKeys({})                                 // → 0
countKeys({ a: [1, 2, 3] })                  // → 1 (arrays not counted as nested obj)
countKeys({ a: 1, b: { c: 2, d: { e: 3 } } }) // → 5
```

---

## Question 41: Flatten Object ⭐⭐⭐
**Difficulty:** Hard | **Time:** 15 mins

### Function Signature
```javascript
function flattenObject(obj, prefix = '') {
  // Flatten nested object with dot notation keys
}
```

### Test Cases
```javascript
flattenObject({ a: 1, b: { c: 2 } })
// → { "a": 1, "b.c": 2 }

flattenObject({ a: { b: { c: { d: 1 } } } })
// → { "a.b.c.d": 1 }

flattenObject({ a: 1, b: [1, 2] })
// → { "a": 1, "b.0": 1, "b.1": 2 }
```

---

## Question 42: Group By Property ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Function Signature
```javascript
function groupBy(arr, key) {
  // Group array of objects by key value
}
```

### Test Cases
```javascript
const students = [
  { name: 'Alice', grade: 'A' },
  { name: 'Bob', grade: 'B' },
  { name: 'Charlie', grade: 'A' }
];

groupBy(students, 'grade')
// → { A: [{name:'Alice',...}, {name:'Charlie',...}], B: [{name:'Bob',...}] }

groupBy([], 'x')  // → {}
```

---

## Question 43: Object Difference ⭐⭐
**Difficulty:** Medium | **Time:** 12 mins

### Function Signature
```javascript
function objectDiff(obj1, obj2) {
  // Return keys where values differ
  // Include keys present in only one object
}
```

### Test Cases
```javascript
objectDiff({ a: 1, b: 2 }, { a: 1, b: 3 })     // → ['b']
objectDiff({ a: 1 }, { a: 1, b: 2 })           // → ['b']
objectDiff({ a: 1, b: 2 }, { a: 1 })           // → ['b']
objectDiff({ a: 1 }, { a: 1 })                 // → []
```

---

## Question 44: Implement `Object.keys()`, `Object.values()`, `Object.entries()` ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Function Signatures
```javascript
function myKeys(obj) { /* Return array of keys */ }
function myValues(obj) { /* Return array of values */ }
function myEntries(obj) { /* Return array of [key, value] pairs */ }
```

### Test Cases
```javascript
const obj = { a: 1, b: 2, c: 3 };

myKeys(obj)     // → ['a', 'b', 'c']
myValues(obj)   // → [1, 2, 3]
myEntries(obj)  // → [['a', 1], ['b', 2], ['c', 3]]

myKeys({})      // → []
```

---

# 📝 SECTION 7: Set & Map (3 Questions)

---

## Question 45: First Non-Repeating Character ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Function Signature
```javascript
function firstNonRepeating(str) {
  // Return first character that appears only once
  // Return null if all repeat
}
```

### Test Cases
```javascript
firstNonRepeating("aabbccd")     // → 'd'
firstNonRepeating("aabbcc")      // → null
firstNonRepeating("abcabc")      // → null
firstNonRepeating("aAbBcC")      // → 'a' (case sensitive)
firstNonRepeating("a")           // → 'a'
firstNonRepeating("")            // → null
```

---

## Question 46: Find Pairs with Sum ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Function Signature
```javascript
function findPairsWithSum(arr, target) {
  // Return all unique pairs that sum to target
  // Use Set/Map for O(n) solution
}
```

### Test Cases
```javascript
findPairsWithSum([1, 2, 3, 4, 5], 5)     // → [[1,4], [2,3]]
findPairsWithSum([1, 1, 2, 3, 3], 4)     // → [[1,3]] (unique pairs only)
findPairsWithSum([1, 2], 5)              // → []
findPairsWithSum([], 5)                   // → []
```

---

## Question 47: Longest Substring Without Repeating ⭐⭐⭐
**Difficulty:** Hard | **Time:** 15 mins

### Function Signature
```javascript
function longestUniqueSubstring(str) {
  // Return length of longest substring without repeating chars
  // Use sliding window with Set
}
```

### Test Cases
```javascript
longestUniqueSubstring("abcabcbb")   // → 3 ("abc")
longestUniqueSubstring("bbbbb")      // → 1 ("b")
longestUniqueSubstring("pwwkew")     // → 3 ("wke")
longestUniqueSubstring("")           // → 0
longestUniqueSubstring("abcdef")     // → 6
```

---

# 📝 SECTION 8: Recursion (3 Questions)

---

## Question 48: Fibonacci with Memoization ⭐⭐
**Difficulty:** Medium | **Time:** 12 mins

### Function Signature
```javascript
function fibonacci(n, memo = {}) {
  // Return nth Fibonacci number
  // Use memoization for efficiency
}
```

### Test Cases
```javascript
fibonacci(0)   // → 0
fibonacci(1)   // → 1
fibonacci(10)  // → 55
fibonacci(50)  // → 12586269025 (fast with memo!)
```

### Compare Efficiency
```javascript
// Without memo: fibonacci(40) takes seconds
// With memo: fibonacci(40) is instant
```

---

## Question 49: Power Function ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Function Signature
```javascript
function power(base, exp) {
  // Calculate base^exp using recursion
  // Handle negative exponents
  // Optimize: use x^n = (x^(n/2))^2 for even n
}
```

### Test Cases
```javascript
power(2, 3)    // → 8
power(2, 10)   // → 1024
power(2, 0)    // → 1
power(2, -2)   // → 0.25
power(0, 5)    // → 0
power(0, 0)    // → 1 (by convention)
```

---

## Question 50: Generate All Subsets ⭐⭐⭐
**Difficulty:** Hard | **Time:** 15 mins

### Function Signature
```javascript
function subsets(arr) {
  // Return all possible subsets (power set)
  // Use recursion
}
```

### Test Cases
```javascript
subsets([1, 2])     // → [[], [1], [2], [1, 2]]
subsets([1, 2, 3])  // → [[], [1], [2], [1,2], [3], [1,3], [2,3], [1,2,3]]
subsets([])         // → [[]]
subsets([1])        // → [[], [1]]
```

### Total Subsets
Array of length n has 2^n subsets.

---

# 📊 Quick Reference: JS Gotchas

## Type Coercion Traps
```javascript
[] + []           // → ""
[] + {}           // → "[object Object]"
{} + []           // → 0 (in console) or "[object Object]"
"5" - 3           // → 2
"5" + 3           // → "53"
null + 1          // → 1
undefined + 1     // → NaN
```

## Comparison Traps
```javascript
null == undefined  // → true
null === undefined // → false
NaN === NaN       // → false
[] == false       // → true
[] == ![]         // → true (!)
```

## Method Return Types
```javascript
typeof toFixed()   // string (not number!)
typeof parseInt()  // number
typeof String()    // string
typeof Number()    // number
typeof Array.isArray([]) // boolean
```

---

## 🎯 Mastery Checklist

After completing all 50 questions, you should be able to:

- [ ] Explain JavaScript type coercion rules
- [ ] Implement built-in methods from scratch
- [ ] Handle edge cases (null, undefined, NaN, empty)
- [ ] Write efficient algorithms (O(n) where possible)
- [ ] Use recursion with memoization
- [ ] Work with nested data structures
- [ ] Debug tricky JavaScript behavior

---

**Good luck! 🚀**
