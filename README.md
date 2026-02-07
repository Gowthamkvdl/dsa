# 🧠 DSA Problem-Solving Cheat Sheet (Java / TCS NQT / Prime)

> A quick-reference guide to identify **which technique to use for which type of problem**.
> Designed for **coding rounds, interviews, and fast recall**.

---

## 1️⃣ Arrays / Simple Iteration

### ✅ Use when

* Counting something
* Tracking max/min
* Continuous property

**Keywords**: `count`, `maximum`, `minimum`, `sum`, `consecutive`

**Examples**

* Max consecutive ones
* Sum of array
* Find largest / smallest

**Pattern**

```java
int curr = 0, max = 0;
for (int x : arr) {
    // logic
}
```

---

## 2️⃣ Hashing (HashMap / HashSet)

### ✅ Use when

* Frequency counting
* Duplicate detection
* Fast lookup needed

**Keywords**: `frequency`, `duplicate`, `how many times`, `first non-repeating`

**Examples**

* Two Sum
* Contains Duplicate
* First non-repeating character
* Smaller numbers than current

**Pattern**

```java
Map<Integer, Integer> map = new HashMap<>();
map.put(x, map.getOrDefault(x, 0) + 1);
```

---

## 3️⃣ Sliding Window

### ✅ Use when

* Subarray / substring problems
* Continuous range
* Window of size `k`

**Keywords**: `subarray`, `substring`, `window`, `at most k`, `at least k`

**Examples**

* Max sum subarray of size k
* Longest substring without repeating characters
* Contains Nearby Duplicate

**Pattern**

```java
int left = 0;
for (int right = 0; right < n; right++) {
    // expand window
    while (condition breaks) {
        // shrink window
        left++;
    }
}
```

---

## 4️⃣ Two Pointers

### ✅ Use when

* Array is sorted
* Comparing from both ends

**Keywords**: `sorted`, `pair`, `two elements`

**Examples**

* Two Sum (sorted array)
* Reverse array
* Palindrome check

**Pattern**

```java
int l = 0, r = n - 1;
while (l < r) {
    l++;
    r--;
}
```

---

## 5️⃣ Sort + Scan

### ✅ Use when

* Order matters after sorting
* Easier neighbor comparison

**Keywords**: `closest`, `median`, `missing`, `duplicate`

**Examples**

* Find Error Numbers
* Median of array
* Merge intervals

**Pattern**

```java
Arrays.sort(arr);
for (int i = 0; i < n - 1; i++) {
    // compare neighbors
}
```

---

## 6️⃣ Backtracking

### ✅ Use when

* All possible combinations needed
* Generating answers

**Keywords**: `all possible`, `generate`, `combinations`, `permutations`, `subsets`

**Examples**

* Subsets
* Permutations
* Combination Sum

**Mental Model**

> Choose → Explore → Unchoose

**Pattern**

```java
void backtrack(...) {
    // base case
    for (...) {
        choose;
        backtrack(...);
        unchoose;
    }
}
```

---

## 7️⃣ Binary Search

### ✅ Use when

* Data is sorted
* Searching for a position or value

**Keywords**: `sorted`, `find position`, `minimum possible`, `maximum possible`

**Examples**

* Search in sorted array
* First / last occurrence
* Capacity or feasibility problems

**Pattern**

```java
while (l <= r) {
    int mid = l + (r - l) / 2;
}
```

---

## 8️⃣ Prefix Sum

### ✅ Use when

* Repeated range sum queries
* Subarray sum problems

**Keywords**: `range sum`, `subarray sum equals k`

**Examples**

* Subarray sum equals k
* Range sum queries

---

## 9️⃣ Greedy

### ✅ Use when

* Local optimal choice works globally
* Step-by-step decisions

**Keywords**: `minimum`, `maximum`, `at each step`

**Examples**

* Activity selection
* Jump Game
* Interval scheduling

---

## 🔟 Simple Recursion

### ✅ Use when

* Problem reduces to smaller input
* Single decision path

**Examples**

* Factorial
* Fibonacci
* Tree traversal

---

## 🚀 Quick Decision Flow

* Need **all possibilities** → Backtracking
* Need **fast lookup / frequency** → HashMap / HashSet
* Continuous range → Sliding Window
* Sorted array → Two Pointers / Binary Search
* Count / max / sum → Simple Loop
* Missing / duplicate → Sort or Hash

---

## 🎯 Final Note

Most people fail not because they can’t code, but because they **choose the wrong approach**.

This cheat sheet helps you:

* Think faster
* Pick the right technique
* Write cleaner solutions

⭐ If this helped you, consider starring the repo.
