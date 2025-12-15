  
### Pattern 1: Sieve of Eratosthenes (Primes)

**How to Identify:**
- **Input:** Integer `n`.
- **Goal:** Count **Primes** up to `n`, or find prime factors for a range.
- **Signal:** "Count primes less than n." Brute force ($O(N\sqrt{N})$) is too slow; Sieve is $O(N \log \log N)$.
- **Logic:** Start from 2. If a number is prime, mark all its multiples (2x, 3x...) as "Not Prime".

**Pseudocode Structure:**

```
def countPrimes(n):
    if n <= 2: return 0
    
    # Initialize: Assume all are prime (True)
    is_prime = [True] * n
    is_prime[0] = is_prime[1] = False
    
    # Iterate only up to sqrt(n)
    for i in range(2, int(n**0.5) + 1):
        if is_prime[i]:
            # Mark multiples starting from i*i
            # Why i*i? Because smaller multiples (e.g., 2*i) were handled by 2
            for multiple in range(i * i, n, i):
                is_prime[multiple] = False
                
    return sum(is_prime)
```

**Explanation of Questions:**
- **Count Primes:** Standard Sieve implementation.
- **Distinct Prime Factors of Product of Array:** Use a sieve to precompute smallest prime factors (SPF) for quick factorization.

---

### Pattern 2: Euclidean Algorithm (GCD & LCM)

**How to Identify:**
- **Input:** Two integers.
- **Goal:** Find **Greatest Common Divisor (GCD)** or **Least Common Multiple (LCM)**.
- **Signal:** "Find GCD," "Water Jug Problem," "Smallest number divisible by...".
- **Logic:** `gcd(a, b) == gcd(b, a % b)`. (Repeat until `b` becomes 0).

**Pseudocode Structure:**

```
def gcd(a, b):
    while b:
        a, b = b, a % b
    return a

def lcm(a, b):
    # LCM formula derived from GCD
    return (a * b) // gcd(a, b)
```

**Explanation of Questions:**
- **Greatest Common Divisor of Strings:** Check if string `A` + `B` == `B` + `A`, then the answer length is `gcd(len(A), len(B))`.
- **Water and Jug Problem:** You can measure `z` liters using jugs `x` and `y` only if `z` is a multiple of `gcd(x, y)` (Bezout's Identity).

---

### Pattern 3: Modular Exponentiation (Fast Power)

**How to Identify:**
- **Input:** Base `x` and Exponent `n`.
- **Goal:** Calculate $x^n$ or $x^n \pmod m$.
- **Signal:** `n` is very large (e.g., $10^9$). $O(N)$ loop will Time Out.
- **Logic:** Divide and Conquer. $x^{10} = (x^5)^2 = (x \cdot (x^2)^2)^2$. Squaring cuts the steps in half ($O(\log N)$).

**Pseudocode Structure:**

```
def myPow(x, n):
    def binaryExp(base, exponent):
        if exponent == 0: return 1
        if exponent < 0: return 1 / binaryExp(base, -exponent)
        
        # If even, square the base and halve the exponent
        if exponent % 2 == 0:
            half = binaryExp(base, exponent // 2)
            return half * half
        else:
            # If odd, multiply base once and proceed
            return base * binaryExp(base, exponent - 1)
            
    return binaryExp(x, n)
```

**Explanation of Questions:**
- **Pow(x, n):** Implement standard power function.
- **Super Pow:** Calculate $a^b \pmod{1337}$ where `b` is an array. (Combine Euler's Theorem with Modular Exponentiation).

---

### Pattern 4: Digit Extraction (Math Simulation)

**How to Identify:**
- **Input:** Integer.
- **Goal:** Reverse digits, Check **Palindrome**, Sum of digits.
- **Signal:** "Reverse Integer," "Happy Number."
- **Logic:** Use Modulo 10 (`% 10`) to get the last digit and Integer Division (`// 10`) to remove it.

**Pseudocode Structure:**

```
def solve(x):
    # Handle negative if needed
    sign = -1 if x < 0 else 1
    x = abs(x)
    result = 0
    
    while x > 0:
        pop = x % 10      # Get last digit
        x = x // 10       # Remove last digit
        
        # Check for overflow before appending
        # if result > MAX // 10: return 0
        
        result = result * 10 + pop # Push digit to new number
        
    return sign * result
```

**Explanation of Questions:**
- **Reverse Integer:** Reverse digits, check for 32-bit overflow.
- **Palindrome Number:** Revert half of the number and compare it to the first half (to avoid overflow).
- **Happy Number:** Sum of squared digits. Use **Floyd’s Cycle Detection** (Fast & Slow pointers) to detect infinite loops.
---
