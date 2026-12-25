# DSA Pattern Revision Sheet


## <span style="color:orange"> 1. Arrays & Hashing </span>

### When to use

-   Need fast lookup, membership checks, counting, grouping, or
    detecting duplicates.
-   Need to relate values to their frequencies or previously seen
    positions.
-   A nested-loop comparison can potentially be replaced with a lookup.

### How to identify it

-   Ask: **Am I repeatedly searching the array for a value?**
-   Ask: **Do I need to remember what I have already seen?**
-   Ask: **Does the answer depend on counts, duplicates, or
    value-to-index mapping?**
-   If yes, consider a `HashSet` or `HashMap`.

### Clues in the question

-   "Duplicate", "unique", "frequency", "count", "anagram".
-   "Find a pair" or "does a complement exist?"
-   "Group words/items by a common property".
-   "First/repeated occurrence" or "seen before".
-   "Top K frequent" may combine frequency counting with a heap or
    bucket sort.

### Common techniques

-   **HashSet:** membership and duplicate detection.
-   **HashMap:** value → count, index, or other associated information.
-   **Frequency map/array:** count occurrences; use an array when the
    value range is small and known.
-   **Complement lookup:** for target `T` and current value `x`, look
    for `T - x`.
-   **Canonical key:** sort a string or build a frequency signature to
    group equivalent items.
-   **One-pass lookup:** check the needed prior value, then store the
    current value. This avoids using the same element twice in pair
    problems.

### Questions to recognize

-   Contains Duplicate → set.
-   Valid Anagram → character frequencies.
-   Two Sum → complement lookup.
-   Group Anagrams → canonical key/frequency signature.
-   Top K Frequent Elements → frequency map + heap or bucket sort.
-   Product of Array Except Self → prefix/suffix products (no division
    when required).
-   Valid Sudoku → sets or frequency tracking per row, column, and box.
-   Longest Consecutive Sequence → set; start counting only at sequence
    starts.

### Common traps / checks

-   Clarify whether duplicates are allowed and whether indices must be
    distinct.
-   Check empty input, one element, negative values, and repeated
    values.
-   Avoid assuming values fit in a small frequency array unless
    constraints guarantee it.
-   For `HashMap`, distinguish missing key from a key mapped to
    zero/null when relevant.
-   Hashing usually gives expected `O(1)` lookup, not guaranteed
    worst-case `O(1)`.

### Complexity reminders

-   One pass with hash lookup: expected `O(n)` time, `O(n)` space.
-   Sorting to create a key: commonly `O(k log k)` per item of length
    `k`.

------------------------------------------------------------------------

## <span style="color:orange"> 2. Two Pointers</span>

### When to use

-   Need to compare or process elements from two positions.
-   Input is sorted, or the problem has a structure that allows one
    pointer to move safely.
-   Need an in-place operation or want to avoid nested-loop pair
    checking.
-   A contiguous range or pair can be narrowed by moving boundaries.

### How to identify it

-   Ask: **Can I start at both ends and eliminate impossible choices?**
-   Ask: **If I move one pointer, can I prove I won't miss a valid
    answer?**
-   Ask: **Does sorting make the relationship between values
    predictable?**
-   Do not use two pointers just because the input is an array; justify
    each pointer movement.

### Clues in the question

-   "Sorted array", "pair/triplet", "target sum".
-   "Palindrome", "reverse", "from both ends".
-   "In-place", "remove duplicates", "move elements".
-   "Container", "maximum area", or choosing between left/right
    boundaries.
-   "Subsequence" or comparing two sequences can suggest two pointers,
    depending on the exact requirement.

### Common variations and movement rules

-   **Opposite-direction pointers:** start at left and right; move the
    pointer whose value/side can improve or eliminate candidates.
-   **Same-direction read/write pointers:** one scans; the other marks
    where the next kept/valid element belongs.
-   **Fast/slow pointers:** move at different speeds to detect cycles or
    find a middle.
-   **Sorted pair sum:** if sum is too small, move left up; if too
    large, move right down.
-   **Three Sum:** sort, fix one value, then use opposite-direction
    pointers for the remaining pair.
-   **Container With Most Water:** move the shorter boundary; the taller
    boundary cannot be the limiting side after keeping the shorter one.

### Questions to recognize

-   Valid Palindrome → compare from both ends.
-   Two Sum II → sorted pair sum.
-   3Sum → sort + fixed index + two pointers.
-   Container With Most Water → opposite ends; move shorter height.
-   Trapping Rain Water → two boundaries + running maximums; process the
    side with the smaller known maximum.
-   Remove Duplicates from Sorted Array → read/write pointers.
-   Linked List Cycle → fast/slow pointers.

### Common traps / checks

-   State the pointer invariant: what does each pointer represent?
-   Explain why moving a particular pointer is safe; don't move pointers
    by intuition alone.
-   For sorted pair sum, account for duplicates if unique pairs are
    required.
-   In `3Sum`, skip duplicate fixed values and duplicate pointer values.
-   Check pointer crossing, empty input, one element, and all-equal
    values.
-   Be careful with off-by-one conditions: `left < right` versus
    `left <= right`.

### Complexity reminders

-   Two-pointer scan after sorting: typically `O(n log n)` total due to
    sorting, then `O(n)` scan.
-   Two-pointer scan on already sorted input: often `O(n)` time and
    `O(1)` extra space.
-   Fast/slow linked-list traversal: `O(n)` time and `O(1)` extra space.

------------------------------------------------------------------------

## <span style="color:orange"> 3. Stack </span>

### When to use

-   Need the most recent unresolved item first (LIFO).
-   Need to match nested structures or reverse the order of processing.
-   Need the next/previous greater or smaller element.
-   A decision for an earlier element becomes clear when a later element
    arrives.

### How to identify it

-   Ask: **Does the newest item need to be handled before older items?**
-   Ask: **Are there opening/closing pairs or nested expressions?**
-   Ask: **Does a new value resolve the answer for previous values?**
-   For next/previous greater/smaller questions, consider a **monotonic
    stack**.

### Clues in the question

-   "Valid parentheses", "matching brackets", "nested".
-   "Next greater/smaller", "previous greater/smaller".
-   "Daily temperatures", "stock span", "largest rectangle".
-   "Evaluate expression", "decode", or undo/reverse-like processing.
-   "Remove adjacent duplicates" can use a stack because the latest item
    may interact with the previous one.

### Common variations and techniques

-   **Basic stack:** push opening/unresolved items; pop when matched or
    resolved.
-   **Monotonic increasing stack:** maintain increasing values (or
    indices); pop while the new value violates the order.
-   **Monotonic decreasing stack:** maintain decreasing values; pop
    while the new value violates the order.
-   **Store indices, not just values:** needed to calculate distance,
    width, or access the original array.
-   **Sentinel:** add a boundary value or process one extra iteration to
    flush remaining stack items, when appropriate.
-   **Expression evaluation:** use stacks for operators/operands,
    respecting precedence and parentheses.

### Questions to recognize

-   Valid Parentheses → push opening brackets; match on closing
    brackets.
-   Min Stack → maintain current minimum alongside values.
-   Evaluate Reverse Polish Notation → operand stack.
-   Generate Parentheses → backtracking (not a stack-first problem).
-   Daily Temperatures → monotonic decreasing stack of indices.
-   Car Fleet → sort by position; compare arrival times; stack can
    represent fleet times, but one variable is enough.
-   Largest Rectangle in Histogram → monotonic increasing stack of
    indices.
-   Car Fleet II → monotonic stack with collision-time reasoning.

### Common traps / checks

-   Decide whether the stack stores values or indices.
-   Define the monotonic direction and the exact pop condition (`<`,
    `<=`, `>`, `>=`).
-   Equal values matter: choose strict/non-strict comparison based on
    whether equal elements should remain.
-   After the scan, check whether unresolved elements need processing.
-   For bracket matching, reject a closing bracket when the stack is
    empty and check the stack is empty at the end.
-   Check empty input and cases with all increasing, all decreasing, or
    equal values.

### Complexity reminders

-   Many monotonic-stack algorithms are `O(n)` because each item is
    pushed and popped at most once.
-   A stack may use `O(n)` extra space.

------------------------------------------------------------------------

## <span style="color:orange"> 3. Binary Search </span>

### When to use

- Need to search in a sorted array or data structure.
- Need to find the first/last occurrence, insertion position, or a boundary.
- Need to find the minimum or maximum value satisfying a condition.
- The search space has a monotonic property: once a condition becomes true/false, it stays that way.
- Can eliminate half of the possible search space at each step.

### How to identify it

- Ask: **Am I searching in sorted data?**
- Ask: **Can I eliminate half of the search space based on a comparison?**
- Ask: **Does a condition change monotonically from false to true or true to false?**
- Ask: **Am I looking for an exact value, a boundary, or an optimal answer?**
- If yes, consider binary search.

### Clues in the question

- "Sorted array", "search", "target".
- "First occurrence", "last occurrence", "lower bound", "upper bound".
- "Minimum possible maximum" or "maximum possible minimum".
- "Smallest value that satisfies a condition".
- "Find the minimum in a rotated sorted array".
- "Search in a rotated sorted array".
- "Can we solve this in logarithmic time?"
- A problem where trying a candidate value gives a predictable true/false result.

### Common techniques

- **Exact search:** Search for a target in a sorted range.
- **Lower bound:** Find the first element greater than or equal to the target.
- **Upper bound:** Find the first element strictly greater than the target.
- **Boundary search:** Find the first true or last true position in a monotonic condition.
- **Binary search on answer:** Search over possible answers instead of array indices; use a feasibility check.
- **Rotated array search:** Identify the sorted half and decide which half can contain the target.
- **Duplicates in rotated arrays:** When boundaries are equal, shrink the search space because the sorted half may be ambiguous.

### Questions to recognize

- Binary Search → exact search.
- Search Insert Position → lower bound.
- Find First and Last Position → lower and upper bound.
- Search in Rotated Sorted Array → modified binary search.
- Find Minimum in Rotated Sorted Array → find rotation point.
- Search a 2D Matrix → binary search on flattened sorted data.
- Koko Eating Bananas → binary search on answer.
- Capacity to Ship Packages Within D Days → binary search on answer.
- Time Based Key-Value Store → binary search on timestamps.
- Median of Two Sorted Arrays → partition-based binary search.

### Common traps / checks

- Choose the correct range convention: inclusive `[left, right]` or half-open `[left, right)`.
- Match the loop condition to the range: `left <= right` for inclusive exact search; `left < right` for typical half-open or boundary search.
- Avoid infinite loops when using `left = mid`; use upper midpoint when necessary.
- Use `left + (right - left) / 2` to avoid midpoint overflow for non-negative indices.
- For binary search on answer, clearly define the feasibility condition and prove it is monotonic.
- For minimum feasible answer, move `right = mid` when feasible.
- For maximum feasible answer, use upper midpoint and move `left = mid` when feasible.
- In rotated arrays, verify which half is sorted before eliminating a half.
- With duplicates, equality may prevent identifying the sorted half; shrinking boundaries can degrade complexity to `O(n)`.
- Check empty input, one element, target outside the range, and duplicate values.
- Always verify what the final `left` or `right` represents.

### Complexity reminders

- Standard binary search: `O(log n)` time, `O(1)` extra space.
- Recursive binary search: `O(log n)` time, `O(log n)` stack space.
- Binary search on answer: `O(log R × C)` time, where `R` is the search-space size and `C` is the cost of the feasibility check.
- Rotated array search with distinct values: `O(log n)` time.
- Rotated array search with duplicates: typically `O(log n)`, worst case `O(n)`.

------------------------------------------------------------------------

## <span style="color:orange"> 4. Sliding Window </span>

### When to use

- Need to process a contiguous subarray or substring.
- Need to find the maximum/minimum sum, length, or number of elements in a window.
- Need to find the longest or shortest substring satisfying a condition.
- Need to calculate something repeatedly over adjacent ranges.
- Can maintain window information incrementally instead of recalculating it from scratch.

### How to identify it

- Ask: **Am I working with a contiguous subarray or substring?**
- Ask: **Can I expand the window by moving the right pointer?**
- Ask: **Can I shrink the window by moving the left pointer?**
- Ask: **Can I maintain the required information as elements enter and leave the window?**
- Ask: **Does the problem ask for the longest, shortest, maximum, or minimum window?**
- If yes, consider sliding window.

### Clues in the question

- "Longest substring" or "shortest substring".
- "Maximum sum of a subarray of size K".
- "Minimum window containing all characters".
- "At most K distinct characters".
- "Without repeating characters".
- "Contiguous subarray" or "contiguous substring".
- "Find the maximum/minimum in every window of size K".
- "Find the number of subarrays satisfying a condition".

### Common techniques

- Fixed-size window: Window size remains constant. Add the new element and remove the element leaving the window.
- Variable-size window: Expand the right pointer and shrink the left pointer whenever the window violates a condition.
- Longest valid window: Expand the window, shrink while invalid, and update the maximum length.
- Smallest valid window: Expand until the condition is satisfied, then shrink while the window remains valid.
- Frequency map: Maintain character or element frequencies inside the current window.
- Running sum: Maintain the sum by adding the incoming element and subtracting the outgoing element.
- Sliding window + HashMap: Track frequencies, distinct elements, or required character counts.
- Sliding window + Monotonic Deque: Maintain maximum or minimum values efficiently inside a fixed-size window.
- Prefix sum + Sliding Window: Useful in certain counting problems where a simple sliding window cannot maintain the required condition.

### Questions to recognize

- Maximum Average Subarray I → fixed-size window.
- Maximum Sum Subarray of Size K → fixed-size window.
- Longest Substring Without Repeating Characters → variable-size window + HashSet/HashMap.
- Longest Repeating Character Replacement → variable-size window + frequency tracking.
- Permutation in String → fixed-size window + character frequencies.
- Find All Anagrams in a String → fixed-size window + frequency tracking.
- Minimum Window Substring → variable-size window + frequency map.
- Sliding Window Maximum → fixed-size window + monotonic deque.
- Minimum Size Subarray Sum → variable-size window.
- Subarray Product Less Than K → variable-size window with positive numbers.

### Common traps / checks

- Sliding window generally works on contiguous ranges, not arbitrary subsequences.
- Identify whether the window size is fixed or variable.
- For variable-size windows, clearly define what makes the window valid or invalid.
- When shrinking, remove the outgoing element's contribution from the window state.
- Update the answer at the correct point: before or after shrinking, depending on the problem.
- Be careful with duplicate characters and frequency counts.
- Do not assume a variable-size sliding window works when negative numbers are present; the required monotonic behavior may break.
- For longest valid window, shrink until valid before updating the maximum.
- For smallest valid window, update the minimum while the window is valid, then shrink.
- Check empty input, one element, window size equal to array length, and window size greater than array length.
- For frequency maps, remove keys when their frequency becomes zero if needed.
- For sliding window maximum, remove indices outside the current window and maintain deque ordering.

### Complexity reminders

- Fixed-size sliding window: typically `O(n)` time, `O(1)` extra space.
- Variable-size sliding window: typically `O(n)` time because each pointer moves at most `n` times.
- Sliding window with HashMap/HashSet: typically `O(n)` time, `O(k)` space, where `k` is the number of tracked distinct elements.
- Sliding window maximum with monotonic deque: `O(n)` time, `O(k)` extra space, where `k` is the window size.
- Recalculating every window from scratch can take `O(n × k)` time; maintaining window state can reduce it to `O(n)`.

------------------------------------------------------------------------

## <span style="color:orange"> 5. Linked List </span>

### When to use

- Need to insert or delete elements without shifting other elements.
- Need to manipulate nodes using references instead of array indices.
- Need to reverse a sequence of nodes.
- Need to detect cycles or find the middle of a linked list.
- Need to merge or rearrange multiple linked lists.
- Need to implement data structures like LRU Cache using HashMap + Doubly Linked List.

### How to identify it

- Ask: **Am I required to manipulate nodes or their connections?**
- Ask: **Do I need to insert or delete nodes frequently?**
- Ask: **Can fast and slow pointers help solve the problem?**
- Ask: **Do I need to reverse, merge, or rearrange nodes?**
- Ask: **Does the problem involve cycles or repeated traversal?**
- If yes, consider Linked List techniques.

### Clues in the question

- "Reverse a linked list".
- "Find the middle node".
- "Detect a cycle" or "cycle entry point".
- "Remove the Nth node from the end".
- "Merge two sorted linked lists".
- "Reorder linked list".
- "Palindrome linked list".
- "Intersection of two linked lists".
- "Add two numbers represented by linked lists".
- "Constant-time insertion and deletion".
- "Least Recently Used (LRU) Cache".

### Common techniques

- Singly Linked List: Each node stores data and a reference to the next node.
- Doubly Linked List: Each node stores references to both previous and next nodes.
- Dummy Node: Use a temporary node before the head to simplify edge cases involving head deletion or insertion.
- Fast and Slow Pointers: Move pointers at different speeds to find the middle or detect cycles.
- Reverse Pointers: Change `next` references to reverse the linked list.
- In-place Reversal: Maintain `prev`, `cur`, and `next` references while reversing links.
- Recursive Reversal: Reverse the remaining list recursively and reconnect nodes.
- Two Pointers: Maintain a fixed gap between pointers to find the Nth node from the end.
- Merge Lists: Compare nodes from two sorted lists and connect the smaller node.
- Split and Merge: Divide a linked list into smaller parts, then merge them; useful for merge sort.
- Cycle Detection: Use Floyd's slow and fast pointer algorithm.
- HashSet: Store visited node references to detect cycles or repeated nodes.
- Intersection: Use two pointers that switch their starting lists to align traversal distances.
- HashMap + Doubly Linked List: Maintain fast lookup and O(1) insertion/deletion, useful for LRU Cache.

### Questions to recognize

- Reverse Linked List → iterative pointer reversal.
- Reverse Linked List II → reverse a sublist.
- Merge Two Sorted Lists → two pointers + dummy node.
- Reorder List → find middle + reverse second half + merge.
- Remove Nth Node From End → fast/slow pointers + dummy node.
- Linked List Cycle → Floyd's cycle detection.
- Linked List Cycle II → detect cycle + find cycle entry.
- Find the Duplicate Number → Floyd's cycle detection on array values.
- Intersection of Two Linked Lists → two pointers with list switching.
- Palindrome Linked List → find middle + reverse second half + compare.
- Add Two Numbers → simultaneous traversal + carry.
- Copy List with Random Pointer → HashMap or interleaving nodes.
- LRU Cache → HashMap + Doubly Linked List.
- Sort List → merge sort.

### Common traps / checks

- Always consider whether the head or tail is changing.
- Before changing a pointer, save the next node if it is still needed.
- For deletion, update both neighboring references in a doubly linked list.
- In a doubly linked list, maintain both `next` and `prev` connections.
- Use a dummy node to simplify deletion of the head.
- Check empty list, single node, and two-node cases.
- Be careful with `null` references before accessing `next` or `prev`.
- In fast/slow pointer problems, verify the loop condition before accessing `fast.next`.
- For cycle detection, compare node references (`==`), not node values.
- For reversing a list, avoid losing the remaining nodes.
- For Nth node from end, maintain the correct gap between pointers.
- For palindrome checking, decide whether the original list must be restored.
- For LRU Cache, maintain these invariants:
  - Head = Most Recently Used.
  - Tail = Least Recently Used.
  - `head.prev == null`.
  - `tail.next == null`.
  - Every linked-list node must exist in the HashMap.
  - Every HashMap node must exist in the linked list.
- In LRU Cache, remove → update → reinsert when modifying a node's sorting position.

### Complexity reminders

- Access by position: O(n) time.
- Search by value: O(n) time.
- Insert/delete at head: O(1) time.
- Insert/delete at tail: O(1) if tail reference is maintained; deletion also requires the previous node in a singly linked list.
- Reverse linked list: O(n) time, O(1) extra space iteratively.
- Find middle using fast/slow pointers: O(n) time, O(1) space.
- Cycle detection: O(n) time, O(1) space.
- Merge two sorted lists: O(n + m) time, O(1) auxiliary space when relinking nodes.
- Merge sort on linked list: O(n log n) time, O(log n) recursion stack space.
- LRU Cache: O(1) average time for get and put using HashMap + Doubly Linked List.

------------------------------------------------------------------------

## <span style="color:orange"> 6. Binary Tree </span>

### When to use

- Need to represent hierarchical data with parent-child relationships.
- Need to search, insert, delete, or traverse nodes.
- Need to find depth, height, diameter, or maximum path sum.
- Need to find relationships between nodes such as ancestors, descendants, or lowest common ancestor.
- Need to process nodes level by level.
- Need to validate or construct a Binary Search Tree.

### How to identify it

- Ask: **Does the problem involve parent-child relationships?**
- Ask: **Do I need to visit every node or a specific subtree?**
- Ask: **Can recursion solve the left and right subtrees independently?**
- Ask: **Does the problem require level-by-level processing?**
- Ask: **Do I need information from both left and right subtrees?**
- If yes, consider Binary Tree traversal techniques.

### Clues in the question

- "Maximum depth", "minimum depth", or "height".
- "Diameter of binary tree".
- "Invert", "serialize", or "deserialize tree".
- "Level order traversal".
- "Path sum" or "maximum path sum".
- "Lowest common ancestor".
- "Validate BST" or "Kth smallest element".
- "Build tree from preorder/inorder traversal".
- "Symmetric tree" or "same tree".
- "Right side view" or "left side view".

### Common techniques

- DFS Preorder: Process root → left → right. Useful for copying, serialization, and tree construction.
- DFS Inorder: Process left → root → right. Produces sorted order in a BST.
- DFS Postorder: Process left → right → root. Useful when parent needs results from children.
- BFS / Level Order: Use a Queue to process nodes level by level.
- Recursive DFS: Solve left and right subtrees recursively.
- Iterative DFS: Use a Stack to simulate recursive traversal.
- Height / Depth: Calculate subtree heights recursively.
- Diameter: Combine left height + right height at each node.
- Path Sum: Track the running sum while traversing root-to-leaf paths.
- Tree Construction: Use traversal order and a HashMap for efficient index lookup.
- BST: Use ordering property: left < root < right.
- Lowest Common Ancestor: Find where the target nodes split into different subtrees.

### Questions to recognize

- Maximum Depth of Binary Tree → DFS / BFS.
- Invert Binary Tree → DFS recursion.
- Same Tree → recursive comparison.
- Subtree of Another Tree → DFS + tree comparison.
- Diameter of Binary Tree → postorder DFS.
- Balanced Binary Tree → DFS + height calculation.
- Binary Tree Level Order Traversal → BFS + Queue.
- Right Side View → BFS / DFS.
- Path Sum → DFS.
- Lowest Common Ancestor → recursive DFS.
- Construct Binary Tree from Preorder and Inorder → recursion + HashMap.
- Validate Binary Search Tree → DFS with min/max boundaries.
- Kth Smallest Element in BST → inorder traversal.
- Binary Tree Maximum Path Sum → postorder DFS.

### Common traps / checks

- Handle null nodes before accessing their children.
- Understand the difference between depth and height.
- Check whether the problem asks for root-to-leaf paths or any path.
- For path problems, determine whether the path must pass through the root.
- For diameter, count edges rather than nodes when required.
- In recursive solutions, clearly define what each function returns.
- For postorder problems, calculate child results before processing the parent.
- In level order traversal, capture the queue size before processing each level.
- For BST validation, use a valid min/max range instead of checking only immediate children.
- For BST inorder traversal, remember that values are processed in sorted order.
- When constructing trees, handle duplicate values according to the problem constraints.
- Check empty tree, single node, skewed tree, and unbalanced tree.

### Complexity reminders

- DFS traversal: O(n) time, O(h) recursion stack space.
- BFS traversal: O(n) time, O(w) queue space, where w is maximum tree width.
- Search in Binary Tree: O(n) time.
- Search in Balanced BST: O(log n) time.
- Search in Skewed BST: O(n) time.
- Diameter calculation: O(n) time, O(h) recursion stack space.
- Validate BST: O(n) time, O(h) recursion stack space.
- Inorder traversal: O(n) time, O(h) recursion stack space.

------------------------------------------------------------------------


## <span style="color:orange"> 7. Tries </span>

### When to use

- Need to store and search words or prefixes efficiently.
- Need to check whether a word or prefix exists.
- Need to find words sharing a common prefix.
- Need autocomplete or dictionary-based search.
- Need to search words in a grid.
- Need to perform prefix-based filtering.

### How to identify it

- Ask: Do multiple strings share common prefixes?
- Ask: Do I need to search by prefix instead of the complete word?
- Ask: Do I need to efficiently store and retrieve a dictionary of words?
- Ask: Do I need to find all words matching a prefix?
- If yes, consider Trie.

### Clues in the question

- "Prefix", "common prefix", or "starts with".
- "Word dictionary" or "word search".
- "Autocomplete" or "suggestions".
- "Search word" or "search prefix".
- "Find all words with a given prefix".
- "Replace words using the shortest root".
- "Maximum XOR" or bitwise prefix matching.
- "Find words in a character grid".

### Common techniques

- Insert: Traverse characters and create missing nodes.
- Search: Traverse characters and check whether the final node marks the end of a word.
- Starts With: Traverse characters; reaching the final node means the prefix exists.
- End of Word: Use a boolean flag to distinguish a complete word from a prefix.
- Prefix Search: Traverse to the prefix node, then explore its descendants.
- DFS on Trie: Collect all words below a given prefix.
- Word Search: Combine Trie with DFS/backtracking on a grid.
- Bitwise Trie: Store bits instead of characters to solve XOR problems.
- Wildcard Search: Use DFS when a wildcard can match multiple characters.

### Questions to recognize

- Implement Trie (Prefix Tree) → Insert / Search / StartsWith.
- Design Add and Search Words → Trie + DFS.
- Word Search II → Trie + DFS + Backtracking.
- Replace Words → Trie + Prefix Search.
- Longest Word in Dictionary → Trie / Sorting.
- Map Sum Pairs → Trie + Prefix Sum.
- Maximum XOR of Two Numbers → Bitwise Trie.
- Count Prefix and Suffix Pairs → Trie / String matching.

### Common traps / checks

- A prefix is not necessarily a complete word.
- Always distinguish `isEnd` from node existence.
- Handle empty strings if allowed by constraints.
- Do not create duplicate nodes for existing characters.
- During deletion, remove nodes only when they have no remaining words.
- For wildcard search, explore all possible matching children.
- For grid search, mark visited cells and restore them during backtracking.
- Use a suitable child structure: array for a fixed alphabet, HashMap for a flexible character set.
- Consider memory usage: Tries can consume more space than HashMap-based word storage.

### Complexity reminders

Let L = word length, N = total number of characters across all inserted words, and K = alphabet size.

- Insert: O(L) time.
- Search: O(L) time.
- Starts With: O(L) time.
- Build Trie: O(N) time.
- Trie Space: O(N × K) worst case with fixed-size child arrays; actual usage depends on shared prefixes.
- Prefix Search: O(L + output size) time.
- DFS over Trie: Depends on the number of visited nodes.
- Bitwise Trie: O(B) per insert/search, where B is the number of bits.

------------------------------------------------------------------------