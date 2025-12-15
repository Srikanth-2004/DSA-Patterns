### Pattern 1: Fast & Slow Pointers (Floyd’s Tortoise & Hare)

**How to Identify:**
- **Input:** A Linked List.
- **Goal:** Detect a **Cycle**, find the **Middle Node**, or determine if it's a Palindrome.
- **Signal:** You need to traverse the list but don't know the length, or you need to find a position relative to the end.

**Pseudocode Structure:**

```
def solve(head):
    slow = head
    fast = head
    
    # Traverse until Fast reaches the end
    while fast is not None and fast.next is not None:
        slow = slow.next          # Move 1 step
        fast = fast.next.next     # Move 2 steps
        
        # specific logic (e.g., check for cycle)
        if slow == fast:
            return True # Cycle found
            
    return slow # 'slow' is now at the middle
```

**Explanation of Questions:**
- **Linked List Cycle:** If `fast` meets `slow`, there is a loop.
- **Middle of the Linked List:** When `fast` reaches the end, `slow` is exactly at the halfway point.
- **Palindrome Linked List:** Find the middle, reverse the second half, and compare it with the first half.

---

### Pattern 2: In-Place Reversal

**How to Identify:**
- **Input:** A Linked List.
- **Goal:** **Reverse** the entire list or a specific sub-section (from index `m` to `n`).
- **Signal:** Constraints usually ask for **$O(1)$ Space** (no creating a new list).

**Pseudocode Structure:**

```
def reverse(head):
    prev = None
    current = head
    
    while current is not None:
        next_temp = current.next  # 1. Save next node
        current.next = prev       # 2. Reverse pointer
        prev = current            # 3. Move prev forward
        current = next_temp       # 4. Move current forward
        
    return prev # New head of the reversed list
```

**Explanation of Questions:**
- **Reverse Linked List:** Standard reversal.
- **Reverse Linked List II:** Reverse only the nodes from position `left` to `right`.
- **Reverse Nodes in k-Group:** Reverse every `k` nodes at a time (Hard variation combining reversal + traversal).

---

### Pattern 3: Dummy Head (Sentinel Node)

**How to Identify:**
- **Input:** Linked List(s).
- **Goal:** **Delete** nodes, **Merge** lists, or modify the structure where the **Head** might change.
- **Signal:** The logic requires handling "edge cases" like deleting the first node or merging into an empty list. A Dummy node simplifies this by ensuring the head always exists.

**Pseudocode Structure:**

```
def solve(head):
    dummy = ListNode(0) # Create a fake node
    dummy.next = head   # Point it to real head
    current = dummy     # Use current to traverse
    
    while current.next:
        # Example: Delete node if value is X
        if current.next.val == target_value:
            current.next = current.next.next # Skip the node
        else:
            current = current.next
            
    return dummy.next # Return the real head (skipping dummy)
```

**Explanation of Questions:**
- **Remove N-th Node From End of List:** Use a dummy to handle the case where you delete the _first_ node.
- **Remove Linked List Elements:** Delete all nodes with value `val`.
- **Merge Two Sorted Lists:** Start with a dummy, then attach the smaller node from list A or list B to `dummy.next`.

---

### Pattern 4: Two Pointers (Merge / Intersect)

**How to Identify:**
- **Input:** Two Linked Lists.
- **Goal:** Find where they **Intersect** or **Merge** them.
- **Signal:** You are comparing two separate chains of nodes.

**Pseudocode Structure (Intersection Example):**

```
def getIntersectionNode(headA, headB):
    ptrA = headA
    ptrB = headB
    
    # Traverse both lists. When one hits end, jump to the OTHER list's head.
    # They will meet at the intersection point or both hit None (no intersection).
    while ptrA != ptrB:
        ptrA = ptrA.next if ptrA else headB
        ptrB = ptrB.next if ptrB else headA
        
    return ptrA # The intersection node
```

**Explanation of Questions:**
- **Intersection of Two Linked Lists:** The logic above equalizes the length difference by swapping heads.
- **Merge k Sorted Lists:** (Hard) Use a Min-Heap (Priority Queue) to keep track of the smallest head among `k` lists, or use Divide & Conquer merging.

---

### Pattern 5: Mathematical Reordering (Indices)

**How to Identify:**
- **Input:** Linked List.
- **Goal:** Reorder nodes based on odd/even positions or specific patterns.
- **Signal:** You need to detach nodes and re-attach them in a different order without changing values.

**Pseudocode Structure (Odd Even List):**

```
def oddEvenList(head):
    if not head: return None
    
    odd = head
    even = head.next
    even_head = even # Save start of even list
    
    while even and even.next:
        odd.next = even.next
        odd = odd.next
        
        even.next = odd.next
        even = even.next
        
    odd.next = even_head # Connect Odd list to Even list
    return head
```

**Explanation of Questions:**
- **Odd Even Linked List:** Group all odd indices together followed by even indices.
- **Partition List:** Move all nodes less than `x` before nodes greater than or equal to `x`.
---
