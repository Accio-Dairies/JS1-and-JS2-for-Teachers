# 🎯 JS1 & JS2 - Practice Set Part 2 (Questions 51-80)

## Advanced Topics: Matrices, Patterns, Searching, Sorting & Complexity

---

## 📊 Question Distribution (Part 2)

| Category | Questions | Concept Coverage |
|----------|-----------|------------------|
| **Star Patterns** | 51-56 | Nested loops, logic building |
| **2D Arrays/Matrices** | 57-64 | Traversal, manipulation, rotation |
| **Searching Algorithms** | 65-70 | Linear, Binary, variations |
| **Sorting Algorithms** | 71-78 | Bubble, Selection, Merge, Quick, .sort() |
| **Time & Space Complexity** | 79-80 | Analysis, optimization |

---

# 📝 SECTION 9: Star Patterns (6 Questions)

---

## Question 51: Right Triangle ⭐
**Difficulty:** Easy | **Time:** 5 mins

### Problem
Print a right-angled triangle of stars.

### Function Signature
```javascript
function rightTriangle(n) {
  // Return array of strings for each row
}
```

### Example: `rightTriangle(5)`
```
*
**
***
****
*****
```

### Test Cases
```javascript
rightTriangle(5)
// → ["*", "**", "***", "****", "*****"]

rightTriangle(3)
// → ["*", "**", "***"]

rightTriangle(1)
// → ["*"]
```

---

## Question 52: Inverted Right Triangle ⭐
**Difficulty:** Easy | **Time:** 5 mins

### Example: `invertedTriangle(5)`
```
*****
****
***
**
*
```

### Function Signature
```javascript
function invertedTriangle(n) {
  // Return array of strings
}
```

---

## Question 53: Pyramid Pattern ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Example: `pyramid(5)`
```
    *
   ***
  *****
 *******
*********
```

### Function Signature
```javascript
function pyramid(n) {
  // Each row i has (2*i - 1) stars
  // Leading spaces = n - i
}
```

### Test Cases
```javascript
pyramid(5)
// → ["    *", "   ***", "  *****", " *******", "*********"]

pyramid(3)
// → ["  *", " ***", "*****"]
```

### 🧠 Pattern Analysis
- Row 1: 4 spaces, 1 star
- Row 2: 3 spaces, 3 stars
- Row 3: 2 spaces, 5 stars
- Row i: (n-i) spaces, (2*i-1) stars

---

## Question 54: Diamond Pattern ⭐⭐⭐
**Difficulty:** Hard | **Time:** 15 mins

### Example: `diamond(5)`
```
    *
   ***
  *****
 *******
*********
 *******
  *****
   ***
    *
```

### Function Signature
```javascript
function diamond(n) {
  // n is the middle row width (must be odd)
  // Combine pyramid + inverted pyramid
}
```

---

## Question 55: Hollow Square ⭐⭐
**Difficulty:** Medium | **Time:** 8 mins

### Example: `hollowSquare(5)`
```
*****
*   *
*   *
*   *
*****
```

### Function Signature
```javascript
function hollowSquare(n) {
  // Stars only on edges
}
```

### Test Cases
```javascript
hollowSquare(5)
// → ["*****", "*   *", "*   *", "*   *", "*****"]

hollowSquare(4)
// → ["****", "*  *", "*  *", "****"]

hollowSquare(2)
// → ["**", "**"]
```

---

## Question 56: Number Pyramid ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Example: `numberPyramid(5)`
```
    1
   121
  12321
 1234321
123454321
```

### Function Signature
```javascript
function numberPyramid(n) {
  // Each row: ascending then descending numbers
}
```

### Pattern Analysis
- Row 1: 1
- Row 2: 1 2 1
- Row 3: 1 2 3 2 1
- Row i: 1 to i, then i-1 to 1

---

# 📝 SECTION 10: 2D Arrays / Matrices (8 Questions)

---

## Question 57: Matrix Row Sum ⭐
**Difficulty:** Easy | **Time:** 5 mins

### Function Signature
```javascript
function rowSums(matrix) {
  // Return array of sum of each row
}
```

### Test Cases
```javascript
rowSums([
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
])
// → [6, 15, 24]

rowSums([[1, 2], [3, 4]])
// → [3, 7]

rowSums([])
// → []
```

---

## Question 58: Matrix Column Sum ⭐
**Difficulty:** Easy | **Time:** 5 mins

### Function Signature
```javascript
function columnSums(matrix) {
  // Return array of sum of each column
}
```

### Test Cases
```javascript
columnSums([
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
])
// → [12, 15, 18]
```

---

## Question 59: Matrix Transpose ⭐⭐
**Difficulty:** Medium | **Time:** 8 mins

### Problem
Convert rows to columns.

### Function Signature
```javascript
function transpose(matrix) {
  // Return transposed matrix
}
```

### Test Cases
```javascript
transpose([
  [1, 2, 3],
  [4, 5, 6]
])
// → [[1, 4], [2, 5], [3, 6]]

transpose([[1, 2], [3, 4], [5, 6]])
// → [[1, 3, 5], [2, 4, 6]]

transpose([[1]])
// → [[1]]
```

### Visual
```
Original:       Transposed:
1 2 3           1 4
4 5 6           2 5
                3 6
```

---

## Question 60: Rotate Matrix 90° Clockwise ⭐⭐⭐
**Difficulty:** Hard | **Time:** 15 mins

### Function Signature
```javascript
function rotateMatrix(matrix) {
  // Rotate 90 degrees clockwise
  // Try to do it in-place for square matrix
}
```

### Test Cases
```javascript
rotateMatrix([
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
])
// → [[7, 4, 1], [8, 5, 2], [9, 6, 3]]
```

### Visual
```
Original:       Rotated 90° CW:
1 2 3           7 4 1
4 5 6    →      8 5 2
7 8 9           9 6 3
```

### Algorithm Hint
Rotate = Transpose + Reverse each row

---

## Question 61: Spiral Matrix Traversal ⭐⭐⭐
**Difficulty:** Hard | **Time:** 20 mins

### Problem
Print matrix elements in spiral order.

### Function Signature
```javascript
function spiralOrder(matrix) {
  // Return elements in spiral order
}
```

### Test Cases
```javascript
spiralOrder([
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
])
// → [1, 2, 3, 6, 9, 8, 7, 4, 5]

spiralOrder([
  [1, 2, 3, 4],
  [5, 6, 7, 8],
  [9, 10, 11, 12]
])
// → [1, 2, 3, 4, 8, 12, 11, 10, 9, 5, 6, 7]
```

### Visual (3x3)
```
1 → 2 → 3
        ↓
4 → 5   6
↑       ↓
7 ← 8 ← 9

Order: 1,2,3,6,9,8,7,4,5
```

---

## Question 62: Diagonal Sum ⭐⭐
**Difficulty:** Medium | **Time:** 8 mins

### Function Signature
```javascript
function diagonalSum(matrix) {
  // Return sum of both diagonals
  // Don't count center twice for odd-sized matrix
}
```

### Test Cases
```javascript
diagonalSum([
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
])
// Primary: 1+5+9 = 15
// Secondary: 3+5+7 = 15
// → 25 (5 counted once!)

diagonalSum([
  [1, 2],
  [3, 4]
])
// → 10 (1+4 + 2+3)
```

---

## Question 63: Search in Sorted Matrix ⭐⭐⭐
**Difficulty:** Hard | **Time:** 15 mins

### Problem
Matrix where each row and column is sorted. Find if target exists.

### Function Signature
```javascript
function searchMatrix(matrix, target) {
  // Return true if target exists
  // Optimize: O(m+n) solution exists!
}
```

### Test Cases
```javascript
const matrix = [
  [1,  4,  7,  11],
  [2,  5,  8,  12],
  [3,  6,  9,  16],
  [7,  10, 13, 17]
];

searchMatrix(matrix, 5)   // → true
searchMatrix(matrix, 20)  // → false
```

### Hint
Start from top-right corner:
- If target < current: move left
- If target > current: move down

---

## Question 64: Set Matrix Zeroes ⭐⭐⭐
**Difficulty:** Hard | **Time:** 15 mins

### Problem
If element is 0, set entire row and column to 0.

### Function Signature
```javascript
function setZeroes(matrix) {
  // Modify matrix in-place
  // Try O(1) space (not counting input)
}
```

### Test Cases
```javascript
setZeroes([
  [1, 1, 1],
  [1, 0, 1],
  [1, 1, 1]
])
// → [[1,0,1], [0,0,0], [1,0,1]]

setZeroes([
  [0, 1, 2],
  [3, 4, 5],
  [6, 7, 8]
])
// → [[0,0,0], [0,4,5], [0,7,8]]
```

---

# 📝 SECTION 11: Searching Algorithms (6 Questions)

---

## Question 65: Linear Search ⭐
**Difficulty:** Easy | **Time:** 5 mins

### Function Signature
```javascript
function linearSearch(arr, target) {
  // Return index of target, -1 if not found
}
```

### Test Cases
```javascript
linearSearch([5, 3, 8, 4, 2], 8)   // → 2
linearSearch([5, 3, 8, 4, 2], 10)  // → -1
linearSearch([], 5)                 // → -1
linearSearch([5], 5)                // → 0
```

### Time Complexity
- Best: O(1) - first element
- Worst: O(n) - last element or not found
- Average: O(n)

---

## Question 66: Binary Search (Iterative) ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Function Signature
```javascript
function binarySearch(arr, target) {
  // arr is SORTED
  // Return index of target, -1 if not found
  // Use iterative approach
}
```

### Test Cases
```javascript
binarySearch([1, 2, 3, 4, 5, 6, 7, 8, 9], 5)   // → 4
binarySearch([1, 2, 3, 4, 5, 6, 7, 8, 9], 1)   // → 0
binarySearch([1, 2, 3, 4, 5, 6, 7, 8, 9], 9)   // → 8
binarySearch([1, 2, 3, 4, 5, 6, 7, 8, 9], 10)  // → -1
binarySearch([], 5)                             // → -1
binarySearch([5], 5)                            // → 0
```

### Algorithm
```javascript
function binarySearch(arr, target) {
  let left = 0;
  let right = arr.length - 1;
  
  while (left <= right) {
    const mid = Math.floor((left + right) / 2);
    
    if (arr[mid] === target) return mid;
    if (arr[mid] < target) left = mid + 1;
    else right = mid - 1;
  }
  
  return -1;
}
```

### Time Complexity: O(log n)

---

## Question 67: Binary Search (Recursive) ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Function Signature
```javascript
function binarySearchRecursive(arr, target, left = 0, right = arr.length - 1) {
  // Recursive implementation
}
```

### Test Cases
Same as Q66

---

## Question 68: Find First and Last Position ⭐⭐⭐
**Difficulty:** Hard | **Time:** 15 mins

### Problem
In a sorted array with duplicates, find first and last index of target.

### Function Signature
```javascript
function searchRange(arr, target) {
  // Return [firstIndex, lastIndex]
  // Return [-1, -1] if not found
}
```

### Test Cases
```javascript
searchRange([5, 7, 7, 8, 8, 8, 10], 8)   // → [3, 5]
searchRange([5, 7, 7, 8, 8, 8, 10], 7)   // → [1, 2]
searchRange([5, 7, 7, 8, 8, 8, 10], 6)   // → [-1, -1]
searchRange([1], 1)                       // → [0, 0]
searchRange([], 0)                        // → [-1, -1]
```

### Hint
Use binary search twice:
1. Find leftmost occurrence
2. Find rightmost occurrence

---

## Question 69: Search Insert Position ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Problem
Find index where target should be inserted to keep array sorted.

### Function Signature
```javascript
function searchInsert(arr, target) {
  // Return index where target is or should be
}
```

### Test Cases
```javascript
searchInsert([1, 3, 5, 6], 5)   // → 2 (found at index 2)
searchInsert([1, 3, 5, 6], 2)   // → 1 (insert between 1 and 3)
searchInsert([1, 3, 5, 6], 7)   // → 4 (insert at end)
searchInsert([1, 3, 5, 6], 0)   // → 0 (insert at beginning)
searchInsert([], 5)              // → 0
```

---

## Question 70: Find Peak Element ⭐⭐⭐
**Difficulty:** Hard | **Time:** 15 mins

### Problem
Find any peak element (greater than neighbors).

### Function Signature
```javascript
function findPeakElement(arr) {
  // Return index of ANY peak element
  // Use binary search for O(log n)
}
```

### Test Cases
```javascript
findPeakElement([1, 2, 3, 1])       // → 2 (arr[2]=3 is peak)
findPeakElement([1, 2, 1, 3, 5, 6, 4]) // → 5 or 1 (multiple peaks)
findPeakElement([1])                // → 0
findPeakElement([1, 2])             // → 1
findPeakElement([2, 1])             // → 0
```

### Binary Search Approach
- If mid > mid+1: peak is on left (including mid)
- If mid < mid+1: peak is on right

---

# 📝 SECTION 12: Sorting Algorithms (8 Questions)

---

## Question 71: Bubble Sort ⭐
**Difficulty:** Easy | **Time:** 10 mins

### Function Signature
```javascript
function bubbleSort(arr) {
  // Sort in-place
  // Return sorted array
}
```

### Algorithm
```javascript
function bubbleSort(arr) {
  const n = arr.length;
  
  for (let i = 0; i < n - 1; i++) {
    let swapped = false;
    
    for (let j = 0; j < n - i - 1; j++) {
      if (arr[j] > arr[j + 1]) {
        [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
        swapped = true;
      }
    }
    
    // Optimization: if no swaps, array is sorted
    if (!swapped) break;
  }
  
  return arr;
}
```

### Test Cases
```javascript
bubbleSort([64, 34, 25, 12, 22, 11, 90])  // → [11, 12, 22, 25, 34, 64, 90]
bubbleSort([5, 4, 3, 2, 1])               // → [1, 2, 3, 4, 5]
bubbleSort([1, 2, 3, 4, 5])               // → [1, 2, 3, 4, 5] (already sorted)
bubbleSort([])                             // → []
```

### Complexity
- Time: O(n²) worst/average, O(n) best (already sorted)
- Space: O(1)

---

## Question 72: Selection Sort ⭐
**Difficulty:** Easy | **Time:** 10 mins

### Function Signature
```javascript
function selectionSort(arr) {
  // Find minimum, swap to front
  // Repeat for remaining array
}
```

### Algorithm
```javascript
function selectionSort(arr) {
  const n = arr.length;
  
  for (let i = 0; i < n - 1; i++) {
    let minIdx = i;
    
    for (let j = i + 1; j < n; j++) {
      if (arr[j] < arr[minIdx]) {
        minIdx = j;
      }
    }
    
    if (minIdx !== i) {
      [arr[i], arr[minIdx]] = [arr[minIdx], arr[i]];
    }
  }
  
  return arr;
}
```

### Complexity
- Time: O(n²) always
- Space: O(1)

---

## Question 73: Insertion Sort ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Function Signature
```javascript
function insertionSort(arr) {
  // Build sorted array one element at a time
  // Like sorting cards in hand
}
```

### Algorithm
```javascript
function insertionSort(arr) {
  for (let i = 1; i < arr.length; i++) {
    const key = arr[i];
    let j = i - 1;
    
    // Shift elements greater than key
    while (j >= 0 && arr[j] > key) {
      arr[j + 1] = arr[j];
      j--;
    }
    
    arr[j + 1] = key;
  }
  
  return arr;
}
```

### Complexity
- Time: O(n²) worst, O(n) best (already sorted)
- Space: O(1)
- **Best for nearly sorted arrays!**

---

## Question 74: Merge Sort ⭐⭐⭐
**Difficulty:** Hard | **Time:** 20 mins

### Function Signature
```javascript
function mergeSort(arr) {
  // Divide and conquer
  // Split, sort halves, merge
}

function merge(left, right) {
  // Merge two sorted arrays
}
```

### Algorithm
```javascript
function mergeSort(arr) {
  if (arr.length <= 1) return arr;
  
  const mid = Math.floor(arr.length / 2);
  const left = mergeSort(arr.slice(0, mid));
  const right = mergeSort(arr.slice(mid));
  
  return merge(left, right);
}

function merge(left, right) {
  const result = [];
  let i = 0, j = 0;
  
  while (i < left.length && j < right.length) {
    if (left[i] <= right[j]) {
      result.push(left[i++]);
    } else {
      result.push(right[j++]);
    }
  }
  
  return result.concat(left.slice(i)).concat(right.slice(j));
}
```

### Test Cases
```javascript
mergeSort([38, 27, 43, 3, 9, 82, 10])  // → [3, 9, 10, 27, 38, 43, 82]
mergeSort([5, 4, 3, 2, 1])             // → [1, 2, 3, 4, 5]
mergeSort([])                           // → []
```

### Complexity
- Time: O(n log n) always
- Space: O(n)
- **Stable sort!**

---

## Question 75: Quick Sort ⭐⭐⭐
**Difficulty:** Hard | **Time:** 20 mins

### Function Signature
```javascript
function quickSort(arr, low = 0, high = arr.length - 1) {
  // Pick pivot, partition, recurse
}

function partition(arr, low, high) {
  // Return pivot's final position
}
```

### Algorithm
```javascript
function quickSort(arr, low = 0, high = arr.length - 1) {
  if (low < high) {
    const pivotIdx = partition(arr, low, high);
    quickSort(arr, low, pivotIdx - 1);
    quickSort(arr, pivotIdx + 1, high);
  }
  return arr;
}

function partition(arr, low, high) {
  const pivot = arr[high];  // Choose last element as pivot
  let i = low - 1;
  
  for (let j = low; j < high; j++) {
    if (arr[j] < pivot) {
      i++;
      [arr[i], arr[j]] = [arr[j], arr[i]];
    }
  }
  
  [arr[i + 1], arr[high]] = [arr[high], arr[i + 1]];
  return i + 1;
}
```

### Complexity
- Time: O(n log n) average, O(n²) worst (sorted array with bad pivot)
- Space: O(log n) stack space
- **Fastest in practice!**

---

## Question 76: Understanding `.sort()` ⭐⭐
**Difficulty:** Medium | **Time:** 10 mins

### Part A: Predict Output
```javascript
const nums = [10, 5, 40, 25, 1000, 1];
console.log(nums.sort());  // What's the output?
```

### 🚨 The Trap!
```javascript
[10, 5, 40, 25, 1000, 1].sort()
// → [1, 10, 1000, 25, 40, 5]  // WRONG! Lexicographic sort!
```

### Part B: Correct Number Sorting
```javascript
function sortNumbers(arr, order = 'asc') {
  // Return properly sorted numbers
  // order: 'asc' or 'desc'
}
```

### Test Cases
```javascript
sortNumbers([10, 5, 40, 25, 1000, 1])           // → [1, 5, 10, 25, 40, 1000]
sortNumbers([10, 5, 40, 25, 1000, 1], 'desc')   // → [1000, 40, 25, 10, 5, 1]
sortNumbers([-5, 10, -3, 0])                    // → [-5, -3, 0, 10]
```

### Correct Implementations
```javascript
// Ascending
arr.sort((a, b) => a - b);

// Descending
arr.sort((a, b) => b - a);
```

---

## Question 77: Custom Sort with `.sort()` ⭐⭐
**Difficulty:** Medium | **Time:** 12 mins

### Part A: Sort Strings by Length
```javascript
function sortByLength(arr) {
  // Sort strings by length (shortest first)
  // If same length, maintain original order (stable)
}
```

### Test Cases
```javascript
sortByLength(['apple', 'pie', 'a', 'banana'])
// → ['a', 'pie', 'apple', 'banana']
```

### Part B: Sort Objects by Property
```javascript
function sortByProperty(arr, prop, order = 'asc') {
  // Sort array of objects by given property
}
```

### Test Cases
```javascript
const students = [
  { name: 'Alice', age: 25 },
  { name: 'Bob', age: 20 },
  { name: 'Charlie', age: 23 }
];

sortByProperty(students, 'age')
// → [{name:'Bob',age:20}, {name:'Charlie',age:23}, {name:'Alice',age:25}]

sortByProperty(students, 'name')
// → [{name:'Alice',...}, {name:'Bob',...}, {name:'Charlie',...}]
```

---

## Question 78: Sort Stability Test ⭐⭐⭐
**Difficulty:** Hard | **Time:** 15 mins

### Problem
Sort array by multiple criteria.

### Function Signature
```javascript
function multiSort(arr) {
  // Sort by: grade (desc), then name (asc)
}
```

### Test Cases
```javascript
const students = [
  { name: 'Charlie', grade: 'B' },
  { name: 'Alice', grade: 'A' },
  { name: 'Bob', grade: 'A' },
  { name: 'David', grade: 'B' }
];

multiSort(students)
// → [
//   { name: 'Alice', grade: 'A' },   // A comes first
//   { name: 'Bob', grade: 'A' },     // Alice before Bob (alphabetical)
//   { name: 'Charlie', grade: 'B' }, // B comes after A
//   { name: 'David', grade: 'B' }    // Charlie before David
// ]
```

### Solution
```javascript
function multiSort(arr) {
  return arr.sort((a, b) => {
    // First by grade (A before B, so ascending)
    if (a.grade !== b.grade) {
      return a.grade.localeCompare(b.grade);
    }
    // Then by name (alphabetical)
    return a.name.localeCompare(b.name);
  });
}
```

---

# 📝 SECTION 13: Time & Space Complexity (2 Questions)

---

## Question 79: Analyze Time Complexity ⭐⭐
**Difficulty:** Medium | **Time:** 15 mins

### Analyze each function's time complexity:

```javascript
// Function A
function funcA(n) {
  for (let i = 0; i < n; i++) {
    console.log(i);
  }
}
// Time: ?

// Function B
function funcB(n) {
  for (let i = 0; i < n; i++) {
    for (let j = 0; j < n; j++) {
      console.log(i, j);
    }
  }
}
// Time: ?

// Function C
function funcC(n) {
  for (let i = 0; i < n; i++) {
    for (let j = 0; j < i; j++) {
      console.log(i, j);
    }
  }
}
// Time: ?

// Function D
function funcD(n) {
  while (n > 1) {
    n = Math.floor(n / 2);
    console.log(n);
  }
}
// Time: ?

// Function E
function funcE(n) {
  for (let i = 1; i < n; i *= 2) {
    console.log(i);
  }
}
// Time: ?

// Function F
function funcF(n) {
  for (let i = 0; i < n; i++) {
    for (let j = 1; j < n; j *= 2) {
      console.log(i, j);
    }
  }
}
// Time: ?

// Function G (Recursion)
function funcG(n) {
  if (n <= 1) return 1;
  return funcG(n - 1) + funcG(n - 1);
}
// Time: ?

// Function H (Recursion with memo)
function funcH(n, memo = {}) {
  if (n <= 1) return 1;
  if (memo[n]) return memo[n];
  memo[n] = funcH(n - 1, memo) + funcH(n - 2, memo);
  return memo[n];
}
// Time: ?
```

### Answers
```javascript
funcA(n)  // O(n)         - single loop
funcB(n)  // O(n²)        - nested loops
funcC(n)  // O(n²)        - 0+1+2+...+(n-1) = n(n-1)/2
funcD(n)  // O(log n)     - halving each time
funcE(n)  // O(log n)     - doubling each time
funcF(n)  // O(n log n)   - outer O(n), inner O(log n)
funcG(n)  // O(2ⁿ)        - exponential (bad!)
funcH(n)  // O(n)         - with memoization
```

---

## Question 80: Optimize for Better Complexity ⭐⭐⭐
**Difficulty:** Hard | **Time:** 20 mins

### Part A: Optimize Two Sum
```javascript
// O(n²) solution
function twoSumSlow(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    for (let j = i + 1; j < arr.length; j++) {
      if (arr[i] + arr[j] === target) {
        return [i, j];
      }
    }
  }
  return [-1, -1];
}

// Write O(n) solution using Map
function twoSumFast(arr, target) {
  // Your optimized code
}
```

### Part B: Optimize Finding Duplicates
```javascript
// O(n²) solution
function hasDuplicateSlow(arr) {
  for (let i = 0; i < arr.length; i++) {
    for (let j = i + 1; j < arr.length; j++) {
      if (arr[i] === arr[j]) return true;
    }
  }
  return false;
}

// Write O(n) solution using Set
function hasDuplicateFast(arr) {
  // Your optimized code
}
```

### Part C: Space-Time Tradeoff
```javascript
// Given: Find if array has pair with sum = target
// Option 1: O(n²) time, O(1) space - nested loops
// Option 2: O(n log n) time, O(1) space - sort then two pointers
// Option 3: O(n) time, O(n) space - hash map

// When would you choose each option?
```

### Answers
```javascript
// Part A: O(n) with Map
function twoSumFast(arr, target) {
  const map = new Map();
  for (let i = 0; i < arr.length; i++) {
    const complement = target - arr[i];
    if (map.has(complement)) {
      return [map.get(complement), i];
    }
    map.set(arr[i], i);
  }
  return [-1, -1];
}

// Part B: O(n) with Set
function hasDuplicateFast(arr) {
  const seen = new Set();
  for (const num of arr) {
    if (seen.has(num)) return true;
    seen.add(num);
  }
  return false;
}

// Or even simpler:
function hasDuplicateFast(arr) {
  return new Set(arr).size !== arr.length;
}
```

---

# 📊 Complexity Cheat Sheet

## Time Complexity (Best to Worst)
```
O(1)        Constant      - Array access, hash lookup
O(log n)    Logarithmic   - Binary search
O(n)        Linear        - Single loop, linear search
O(n log n)  Linearithmic  - Merge sort, quick sort (avg)
O(n²)       Quadratic     - Nested loops, bubble sort
O(2ⁿ)       Exponential   - Recursive fibonacci (no memo)
O(n!)       Factorial     - Permutations
```

## Space Complexity
```
O(1)        In-place algorithms (bubble, selection, insertion sort)
O(log n)    Recursive algorithms with log depth (quick sort)
O(n)        Creating new array, hash map, merge sort
O(n²)       2D matrix
```

## Sorting Algorithm Comparison
```
Algorithm       Time (Best)   Time (Avg)    Time (Worst)  Space    Stable?
─────────────────────────────────────────────────────────────────────────
Bubble Sort     O(n)          O(n²)         O(n²)         O(1)     Yes
Selection Sort  O(n²)         O(n²)         O(n²)         O(1)     No
Insertion Sort  O(n)          O(n²)         O(n²)         O(1)     Yes
Merge Sort      O(n log n)    O(n log n)    O(n log n)    O(n)     Yes
Quick Sort      O(n log n)    O(n log n)    O(n²)         O(log n) No
JS .sort()      O(n log n)    O(n log n)    O(n log n)    O(log n) Yes*
```
*Modern JS engines use Timsort (stable)

---

# 🎯 Mastery Checklist (Part 2)

After completing questions 51-80, you should be able to:

- [ ] Draw any star pattern with nested loops
- [ ] Traverse matrices in any order (row, column, spiral, diagonal)
- [ ] Implement binary search and its variations
- [ ] Write all basic sorting algorithms from scratch
- [ ] Use `.sort()` correctly with compare functions
- [ ] Analyze time complexity of any code
- [ ] Optimize O(n²) solutions to O(n) using hash maps
- [ ] Explain space-time tradeoffs

---

**Combined Total: 80 Questions for JS1 & JS2 Mastery! 🚀**
