# 🧩 Challenge: Concentric Number Matrix

<p align="center">
  <img src="https://img.shields.io/badge/Difficulty-Medium-yellow?style=for-the-badge" alt="Difficulty"/>
  <img src="https://img.shields.io/badge/Topic-Multidimensional_Arrays-blueviolet?style=for-the-badge" alt="Topic"/>
  <img src="https://img.shields.io/badge/Focus-Mathematical_Logic-cyan?style=for-the-badge" alt="Focus"/>
</p>

---

## 📝 Problem Statement

Print a concentric pattern of numbers from $1$ to $n$ in a square matrix layout as shown below. Every position in the matrix contains an integer determined by its distance from the outer boundaries, with concentric layers decreasing in value down to $1$ at the exact center.

Each of the numbers on a single row must be separated by a single space.

### Example Visual Target ($n = 4$)
```text
4 4 4 4 4 4 4  
4 3 3 3 3 3 4   
4 3 2 2 2 3 4   
4 3 2 1 2 3 4   
4 3 2 2 2 3 4   
4 3 3 3 3 3 4   
4 4 4 4 4 4 4
```
---
## 📥 Input Format
The input will contain a single integer $n$.
---

### Output Format
Print the complete grid pattern generation. The grid has exactly $2n - 1$ rows and $2n - 1$ columns. Each element within a row must be separated by a single space character.

---
### 💡 Algorithmic Hint
For any cell situated at index position (i, j) inside a $0$-indexed grid of size (2n - 1) x (2n - 1), the value can be determined mathematically by evaluating the minimum distance from the cell to any of the four outer walls.

- $$\text{Value}(i, j) = n - \min(i, j, (2n - 2) - i, (2n - 2) - j)$$

---

### Test Case Scenarios
#### Sample 0
##### Input:
```text
2
```
##### Output:
```text
2 2 2
2 1 2
2 2 2
```
#### Sample 1
##### Input:
```text
5
```
##### Output:
```text
5 5 5 5 5 5 5 5 5
5 4 4 4 4 4 4 4 5
5 4 3 3 3 3 3 4 5
5 4 3 2 2 2 3 4 5
5 4 3 2 1 2 3 4 5
5 4 3 2 2 2 3 4 5
5 4 3 3 3 3 3 4 5
5 4 4 4 4 4 4 4 5
5 5 5 5 5 5 5 5 5
```
#### Sample 2
##### Input:
```text
7
```
##### Output:
```text
7 7 7 7 7 7 7 7 7 7 7 7 7
7 6 6 6 6 6 6 6 6 6 6 6 7
7 6 5 5 5 5 5 5 5 5 5 6 7
7 6 5 4 4 4 4 4 4 4 5 6 7
7 6 5 4 3 3 3 3 3 4 5 6 7
7 6 5 4 3 2 2 2 3 4 5 6 7
7 6 5 4 3 2 1 2 3 4 5 6 7
7 6 5 4 3 2 2 2 3 4 5 6 7
7 6 5 4 3 3 3 3 3 4 5 6 7
7 6 5 4 4 4 4 4 4 4 5 6 7
7 6 5 5 5 5 5 5 5 5 5 6 7
7 6 6 6 6 6 6 6 6 6 6 6 7
7 7 7 7 7 7 7 7 7 7 7 7 7
```
---