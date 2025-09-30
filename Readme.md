# ⏱️ Big O Notation in C++
## 🎯 Objective  
To explore and comprehend **Big O Notation** in C++ for evaluating the **time and space complexity** of algorithms, and to develop basic programs that illustrate various complexity classes.
---
## 📚 Theoretical Background  
**Big O Notation** is a mathematical framework used to characterize the **upper limit** of an algorithm's performance. It offers a systematic approach to categorize algorithms based on how their execution time or memory consumption scales with increasing input size.
### 🔑 Key Properties of Big O Notation  
- **Asymptotic Behavior**: Concentrates on performance trends as input size `n` approaches infinity.  
- **Hardware Agnostic**: Abstracts away machine-specific and implementation-level details.  
- **Worst-Case Bound**: Represents the maximum resources an algorithm might consume.  
- **Coefficient Elimination**: Removes constant factors and insignificant terms.  
### 🔄 Typical Time Complexity Classes  
- **O(1)** → Constant complexity (unaffected by input size).  
- **O(log n)** → Logarithmic complexity (e.g., binary search algorithms).  
- **O(n)** → Linear complexity (e.g., sequential search).  
- **O(n log n)** → Quasi-linear complexity (e.g., efficient sorting algorithms).  
- **O(n²)** → Quadratic complexity (e.g., nested iteration sorting).  
- **O(2<sup>n</sup>)** → Exponential complexity (e.g., naive recursive solutions).  
- **O(n!)** → Factorial complexity (e.g., exhaustive permutation generation).  
---
## 📋 Algorithms Illustrating Different Complexities  
### 🧾 O(1) – Constant Complexity  
1. Begin  
2. Retrieve an array element using direct indexing.  
3. Display the retrieved element.  
4. Terminate  
---
### 🧾 O(n) – Linear Complexity  
1. Begin  
2. Accept an array containing `n` elements.  
3. Iterate through each element from index `0` to `n-1`:  
   - Output the current element.  
4. Terminate  
---
### 🧾 O(n²) – Quadratic Complexity  
1. Begin  
2. Accept an array containing `n` elements.  
3. Execute nested loops with `i = 0` to `n-1`:  
   - Inner loop with `j = 0` to `n-1`:  
     - Output the coordinate pair `(i, j)`.  
4. Terminate  
---
### 🧾 O(log n) – Logarithmic Complexity (Binary Search)  
1. Begin  
2. Accept a sorted array and search target.  
3. Set `low = 0`, `high = n-1`.  
4. Repeat while `low <= high`:  
   - Calculate `mid = (low + high)/2`.  
   - If `arr[mid]` matches the target, return the index.  
   - If `arr[mid]` exceeds the target, update `high = mid - 1`.  
   - Otherwise, update `low = mid + 1`.  
5. If unsuccessful, display "Element not present".  
6. Terminate  
---
### 🧾 O(2<sup>n</sup>) – Exponential Complexity (Recursive Fibonacci)  
1. Begin  
2. Implement recursive function `fib(n)`:  
   - Base case: If `n <= 1`, return `n`.  
   - Recursive case: return `fib(n-1) + fib(n-2)`.  
3. Invoke `fib(n)` with desired input `n`.  
4. Terminate  
---
## 🧩 Complexity Comparison Chart  
| Complexity | Representative Algorithm | Performance Trend |
|------------|-------------------------|-------------------|
| O(1)       | Direct array indexing   | Fixed             |
| O(log n)   | Binary search           | Logarithmic       |
| O(n)       | Sequential search       | Proportional      |
| O(n log n) | Efficient sorting       | Quasi-linear      |
| O(n²)      | Nested loop sorting     | Polynomial        |
| O(2<sup>n</sup>)     | Naive Fibonacci         | Exponential       |
| O(n!)      | Permutation generation  | Factorial         |
---
## 🚀 Practical Uses  
- **Performance Evaluation** → Benchmark different algorithmic approaches.  
- **Data Structure Analysis** → Assess efficiency of core operations.  
- **Resource Optimization** → Select optimal solutions for large-scale problems.  
- **System Design** → Predict scalability and response characteristics.  
---
## 🧠 Summary  
- Big O Notation establishes a **universal metric** for assessing algorithmic performance.  
- It emphasizes **long-term growth patterns**, disregarding constant multipliers and minor terms.  
- Algorithms solving identical problems may exhibit vastly different efficiency profiles.  
- Understanding Big O is fundamental for **technical interviews, competitive coding, and building performant software systems**.
