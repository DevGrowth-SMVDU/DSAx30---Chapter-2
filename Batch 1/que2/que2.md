<div align="center">

<!-- TECH CONSOLE HEADER -->
<img src="https://capsule-render.vercel.app/api?type=rect&color=030712&height=15&width=100%"/>
<img src="https://capsule-render.vercel.app/api?type=soft&color=0:030712,30:11001c,70:240038,100:030712&height=60&section=header&animation=twinkle" width="100%"/>

<!-- TERMINAL TYPING LOGO -->
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=40&duration=1000&pause=500&color=d8b4fe&center=true&vCenter=true&width=900&height=80&lines=%E2%98%A3+CHALLENGE+%3A%3A+REVERSE_ARRAY_;" />
</p>

<code>[DATA_STRUCTURES] MEMORY LINEAGE INVERSION</code>

<br/><br/>

<!-- REPO BADGES -->
<img src="https://img.shields.io/badge/Difficulty-Easy-green?style=flat-square&labelColor=0d0714" alt="Difficulty"/>
<img src="https://img.shields.io/badge/Topic-Arrays-blueviolet?style=flat-square&labelColor=0d0714" alt="Topic"/>
<img src="https://img.shields.io/badge/Memory-Contiguous-cyan?style=flat-square&labelColor=0d0714" alt="Memory Layout"/>

<br/><br/>
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:030712,50:a855f7,100:030712&height=1" width="90%"/>

</div>

---

### 📡 Problem Manifest

An array is a data structure that stores elements of the same type in a contiguous block of memory. In an array, $A$, of size $N$, each memory location has some unique index, $i$ (where $0 \le i < N$), that can be referenced as $A[i]$ or $A_i$.

Your task is to reverse an array of integers.

> [!NOTE]
> If you've already solved our C++ domain's Arrays Introduction challenge, you may want to skip this.

---

### 📥 Input Format

* The first line contains an integer, $N$, the number of integers in $A$.
* The second line contains $N$ space-separated integers that make up $A$.

### 📤 Output Format

* Return or print the array elements in reverse chronological order, separated by a single space.

---

### 📋 Constraints

* $1 \le N \le 10^3$
* $1 \le A[i] \le 10^4$, where $A[i]$ is the $i^{th}$ integer in $A$

---

### 🧪 Execution Scenarios

#### 🔹 Example 0
**Given Input:**
$$A = [1, 2, 3]$$

**Expected Return:**
$$[3, 2, 1]$$

---

### 🛠️ Function Template Target

Complete the function `reverseArray` with the following parameter(s):

* **Parameters:** `int A[n]`: the array to reverse
* **Returns:** `int[n]`: the reversed array

```bash
/*
 * Complete the 'reverseArray' function below.
 *
 * The function is expected to return an INTEGER_ARRAY.
 * The function accepts INTEGER_ARRAY a as parameter.
 */

vector<int> reverseArray(vector<int> a) {
    // Write your algorithmic execution logic here
}
```