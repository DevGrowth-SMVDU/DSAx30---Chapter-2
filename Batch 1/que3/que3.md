<div align="center">

<!-- TECH CONSOLE HEADER -->
<img src="https://capsule-render.vercel.app/api?type=rect&color=030712&height=15&width=100%"/>
<img src="https://capsule-render.vercel.app/api?type=soft&color=0:030712,30:11001c,70:240038,100:030712&height=60&section=header&animation=twinkle" width="100%"/>

<!-- TERMINAL TYPING LOGO -->
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=40&duration=1000&pause=500&color=d8b4fe&center=true&vCenter=true&width=900&height=80&lines=%E2%98%A3+CHALLENGE+%3A%3A+LEFT_ROTATION_;" />
</p>

<code>[DATA_STRUCTURES] CIRCULAR ARRAY SHIFT PIPELINE</code>

<br/><br/>

<!-- REPO BADGES -->
<img src="https://img.shields.io/badge/Difficulty-Easy--Medium-yellow?style=flat-square&labelColor=0d0714" alt="Difficulty"/>
<img src="https://img.shields.io/badge/Topic-Circular_Arrays-blueviolet?style=flat-square&labelColor=0d0714" alt="Topic"/>
<img src="https://img.shields.io/badge/Time_Complexity-O(n)-22c55e?style=flat-square&labelColor=0d0714" alt="Time Complexity"/>

<br/><br/>
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:030712,50:a855f7,100:030712&height=1" width="90%"/>

</div>

---

### 📡 Problem Manifest

A *left rotation* operation on a circular array shifts each of the array's elements $1$ unit to the left. The elements that fall off the left end reappear at the right end. 

Given an integer $d$, rotate the array that many steps to the left and return the result.

---

### 📥 Input Format

* The first line contains two space-separated integers that denote $n$, the number of integers, and $d$, the number of left rotations to perform.
* The second line contains $n$ space-separated integers that describe $arr[]$.

### 📤 Output Format

* Return or print the updated array where each integer is separated by a single space character after executing $d$ left shifts.

---

### 📋 Constraints

* $1 \le n \le 10^5$
* $1 \le d \le n$
* $1 \le a[i] \le 10^6$

---

### 🧪 Execution Scenarios

#### 🔹 Example Framework
**Parameters:**
$$d = 2$$
$$arr = [1, 2, 3, 4, 5]$$

**Result Mutation:**
$$arr' = [3, 4, 5, 1, 2]$$

#### 🔹 Sample Test Case 0
**STDIN Input:**
```text
5 4
1 2 3 4 5
```
#### Sample Output:
```test
5 1 2 3 4
```
---
#### Function Template Target
Complete the function rotateLeft inside your solution environment:
- Parameters:
    - int d: the amount to rotate by
    - int arr[n]: the array to rotate
- Returns: int[n]: the rotated array
```bash
/*
 * Complete the 'rotateLeft' function below.
 *
 * The function is expected to return an INTEGER_ARRAY.
 * The function accepts following parameters:
 *  1. INTEGER d
 *  2. INTEGER_ARRAY arr
 */

vector<int> rotateLeft(int d, vector<int> arr) {
    // Write your optimal algorithmic block here
}
```
---