# Longest-Valid-Parentheses

## Problem Statement

Given a string containing only the characters `(` and `)`, find and return the length of the longest valid (well-formed) parentheses substring.

A valid parentheses substring is one in which every opening parenthesis has a corresponding closing parenthesis in the correct order.

### Examples

**Example 1:**
```text
Input:  s = "(()"
Output: 2
Explanation: The longest valid substring is "()".
```

**Example 2:**
```text
Input:  s = ")()())"
Output: 4
Explanation: The longest valid substring is "()()".
```

**Example 3:**
```text
Input:  s = ""
Output: 0
Explanation: An empty string contains no valid parentheses.
```

## Approach: Stack

This problem is solved using a Stack Data Structure to keep track of the indices of parentheses.

Instead of storing the actual characters, we store their indices to calculate the length of valid substrings efficiently.

### Algorithm

1. Initialize a stack and push `-1` as the base index.
2. Traverse the string from left to right.
3. If the current character is `(`, push its index onto the stack.
4. If the current character is `)`:
   - Pop the top element from the stack.
   - If the stack becomes empty, push the current index as the new base index.
   - Otherwise, calculate the valid substring length using `current index - top index`.
5. Update the maximum length whenever a longer valid substring is found.
6. Return the maximum length.

## C++ Solution

```cpp
#include <iostream>
#include <stack>
#include <string>
#include <algorithm>
using namespace std;

int longestValidParentheses(string s) {
    stack<int> st;
    st.push(-1);

    int maxLength = 0;

    for (int i = 0; i < s.length(); i++) {

        if (s[i] == '(') {
            st.push(i);
        }
        else {
            st.pop();

            if (st.empty()) {
                st.push(i);
            }
            else {
                maxLength = max(maxLength, i - st.top());
            }
        }
    }

    return maxLength;
}

int main() {
    string s;
    getline(cin, s);

    cout << longestValidParentheses(s);

    return 0;
}
```

## Dry Run

Consider the input:

` s = ")()())" `

| Index | Character | Stack (after operation) | Maximum Length |
|---|---|---|---|
| Initial | - | [-1] | 0 |
| 0 | ) | [0] | 0 |
| 1 | ( | [0, 1] | 0 |
| 2 | ) | [0] | 2 |
| 3 | ( | [0, 3] | 2 |
| 4 | ) | [0] | 4 |
| 5 | ) | [5] | 4 |

**Final Output:**
```text
4
```

The longest valid parentheses substring is `()()`.

## Complexity Analysis

Let `n` be the length of the input string.

- **Time Complexity: O(n)** – The string is traversed once, and each index is pushed and popped from the stack at most once.
- **Space Complexity: O(n)** – In the worst case, the stack can store indices of all opening parentheses.

## Test Cases

| Input | Expected Output |
|---|---|
| `(()` | 2 |
| `)()())` | 4 |
| Empty string | 0 |
| `()(())` | 6 |
| `((()))` | 6 |
| `))))` | 0 |
| `((((` | 0 |
| `()()` | 4 |

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/ek-coder/Longest-Valid-Parentheses.git
```

2. Navigate to the project directory:

```bash
cd Longest-Valid-Parentheses
```

3. Compile the program:

```bash
g++ main.cpp -o main
```

4. Run the program:

```bash
./main
```

5. Enter the input string and get the result.

## Technologies Used

- Programming Language: C++
- Data Structure: Stack
- Concepts: String Manipulation, Index Tracking, Stack Operations, Algorithm Optimization

## Author

**Lakshay Verma**

GitHub: [ek-coder](https://github.com/ek-coder)

---

*This solution efficiently finds the longest valid parentheses substring using a stack-based approach with O(n) time complexity.*
