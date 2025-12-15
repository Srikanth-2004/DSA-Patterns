
### Pattern 1: Monotonic Stack

**How to Identify:**
- **Input:** An Array.
- **Goal:** Find the **Next Greater Element**, **Next Smaller Element**, or **Span** of days.
- **Signal:** You need to find the _nearest_ element that satisfies a size condition (larger/smaller) for every element. $O(N^2)$ is too slow; you need $O(N)$.

**Pseudocode Structure:**

```
def solve(nums):
    stack = [] # Stores indices or values
    result = [-1] * len(nums)
    
    for i in range(len(nums)):
        # While stack is not empty AND current val > top of stack
        # This means we found the "Next Greater" for the guy in the stack
        while stack and nums[i] > nums[stack[-1]]:
            index = stack.pop()
            result[index] = nums[i]
            
        stack.append(i)
        
    return result
```

**Explanation of Questions:**
- **Next Greater Element:** (The one you solved) Find the first bigger number to the right.
- **Daily Temperatures:** Find how many days you have to wait for a warmer temperature.
- **Largest Rectangle in Histogram:** (Hard) Use a stack to find boundaries where a bar is the "smallest" in that range to calculate area.

---

### Pattern 2: Parentheses Matching (Validity)

**How to Identify:**
- **Input:** String containing `(`, `)`, `{`, `}`, `[`, `]`.
- **Goal:** Check if the string is **Valid** or **Balanced**.
- **Signal:** Every "Opening" symbol must have a corresponding "Closing" symbol in the correct reverse order (Last In, First Out).

**Pseudocode Structure:**

```
def isValid(s):
    stack = []
    mapping = {")": "(", "}": "{", "]": "["}
    
    for char in s:
        if char in mapping: # It is a Closing bracket
            # Check if stack is empty OR top doesn't match
            top_element = stack.pop() if stack else '#'
            if mapping[char] != top_element:
                return False
        else:
            # It is an Opening bracket
            stack.append(char)
            
    return not stack # True if stack is empty
```

**Explanation of Questions:**
- **Valid Parentheses:** Check if brackets close correctly.
- **Simplify Path:** (Canonical Path) Use a stack to handle directory navigation like `..` (pop) and `.` (ignore).
- **Remove All Adjacent Duplicates:** Recursively remove duplicates like "abbaca" $\to$ "ca".

---

### Pattern 3: String Decoding / Calculator (Nested Logic)

**How to Identify:**
- **Input:** A string with numbers and operators `3[a2[c]]` or `(1 + (4 + 5))`.
- **Goal:** Evaluate the expression or expand the string.
- **Signal:** You have **Nested** structures. You need to process the deepest level first and then bubble up.

**Pseudocode Structure (Decode String Example):**

```
def decodeString(s):
    stack = []
    current_num = 0
    current_str = ''
    
    for char in s:
        if char.isdigit():
            current_num = current_num * 10 + int(char)
        elif char == '[':
            # Save state (current string and number) to stack
            stack.append((current_str, current_num))
            current_str = ''
            current_num = 0
        elif char == ']':
            # Restore state
            prev_str, num = stack.pop()
            current_str = prev_str + (num * current_str)
        else:
            current_str += char
            
    return current_str
```

**Explanation of Questions:**
- **Decode String:** Turn `3[a]2[bc]` into `aaabcbc`.
- **Basic Calculator:** Evaluate math expressions with parentheses.
- **Evaluate Reverse Polish Notation (RPN):** Evaluate expressions like `["2", "1", "+", "3", "*"]` ((2+1) * 3).

---

### Pattern 4: Min/Max Stack (O(1) Retrieval)

**How to Identify:**
- **Input:** Stack operations.
- **Goal:** Implement a Stack that supports `push`, `pop`, `top`, AND `getMin()` / `getMax()`.
- **Signal:** You need to retrieve the minimum element in constant time, regardless of what is pushed or popped.

**Pseudocode Structure:**

```
class MinStack:
    def __init__(self):
        self.stack = []
        self.min_stack = [] # Keeps track of min at each level
        
    def push(self, val):
        self.stack.append(val)
        # If min_stack is empty OR val is smaller than current min
        if not self.min_stack or val <= self.min_stack[-1]:
            self.min_stack.append(val)
            
    def pop(self):
        val = self.stack.pop()
        # If we popped the current minimum, pop from min_stack too
        if val == self.min_stack[-1]:
            self.min_stack.pop()
            
    def getMin(self):
        return self.min_stack[-1]
```

**Explanation of Questions:**
- **Min Stack:** Retrieve minimum value in O(1).
- **Max Stack:** Similar logic for maximum.
---