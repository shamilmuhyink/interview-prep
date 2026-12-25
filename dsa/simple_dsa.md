# Simple DSA Questions for Java Developers

This document contains **50** common, fundamental Data Structures and Algorithms (DSA) questions frequently asked in Java developer interviews (service & product companies), along with optimized answers and Java code snippets.
**Questions are sorted by frequency and probability of being asked in a real interview, starting from the most commonly asked.**

---

## 🔴 Tier 1: Extremely High Frequency (Must-Know)

### Q1. Two Sum — Find two numbers that add up to a target.
**LeetCode description:** Given an array of integers `nums` and an integer `target`, return indices of the two numbers whose sum is `target`. Assume exactly one valid answer and do not use the same element twice.

**Algorithm:**

1. Use a hash map that stores each visited number and its index.
2. Scan left to right.
3. For each number, look up `target - number` in a map of previously seen values and indices.
4. Store the current number if no match is found.
5. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
6. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(N)

```java
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> map = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (map.containsKey(complement))
            return new int[] { map.get(complement), i };
        map.put(nums[i], i);
    }
    return new int[]{};
}
```

### Q2. Valid Parentheses — Check if brackets are balanced using a Stack.
**LeetCode description:** Given a string containing only `()[]{}`, determine whether every opening bracket is closed by the same type in the correct order.

**Algorithm:**

1. Use a stack that stores the closing bracket expected for each opening bracket.
2. Push the expected closing bracket for each opening bracket.
3. On a closing bracket, it must match the stack top.
4. At the end the stack must be empty.
5. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
6. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(N)

```java
public boolean isValid(String s) {
    Deque<Character> stack = new ArrayDeque<>();
    for (char c : s.toCharArray()) {
        if (c == '(') stack.push(')');
        else if (c == '{') stack.push('}');
        else if (c == '[') stack.push(']');
        else if (stack.isEmpty() || stack.pop() != c) return false;
    }
    return stack.isEmpty();
}
```

### Q3. Reverse a Singly Linked List.
**LeetCode description:** Given the head of a singly linked list, reverse the list and return the reversed list's head.

**Algorithm:**

1. Use a singly linked list and three pointers: previous, current, and next.
2. Track previous and current nodes.
3. Detach the current node's next temporarily, point it to previous, then advance previous and current.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1)

```java
public ListNode reverseList(ListNode head) {
    ListNode prev = null, current = head;
    while (current != null) {
        ListNode next = current.next;
        current.next = prev;
        prev = current;
        current = next;
    }
    return prev;
}
```

### Q4. Detect a Cycle in a Linked List (Floyd's Algorithm).
**LeetCode description:** Given the head of a linked list, determine whether the list has a cycle.

**Algorithm:**

1. Use a singly linked list with a slow pointer and a fast pointer.
2. Move one pointer one node at a time and another two nodes at a time.
3. If they meet, there is a cycle.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1)

```java
public boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}
```

### Q5. Maximum Subarray Sum (Kadane's Algorithm).
**LeetCode description:** Given an integer array, find the contiguous subarray with the largest sum and return its sum.

**Algorithm:**

1. Use variables for the current running sum and the maximum sum found.
2. Maintain the best sum ending at each position.
3. Reset a negative running sum before adding the next value, and track the global maximum.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1)

```java
public int maxSubArray(int[] nums) {
    int maxSum = nums[0], currentSum = 0;
    for (int num : nums) {
        if (currentSum < 0) currentSum = 0;
        currentSum += num;
        maxSum = Math.max(maxSum, currentSum);
    }
    return maxSum;
}
```

### Q6. Best Time to Buy and Sell Stock — One transaction for max profit.
**LeetCode description:** Given an array where `prices[i]` is the stock price on day `i`, choose one earlier buying day and later selling day to maximize profit; return 0 if no profit is possible.

**Algorithm:**

1. Use variables for the minimum price seen and the maximum profit found.
2. Track the minimum price seen and update the maximum price minus that minimum on each day.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1)

```java
public int maxProfit(int[] prices) {
    int minPrice = Integer.MAX_VALUE, maxProfit = 0;
    for (int price : prices) {
        minPrice = Math.min(minPrice, price);
        maxProfit = Math.max(maxProfit, price - minPrice);
    }
    return maxProfit;
}
```

### Q7. Merge Two Sorted Linked Lists.
**LeetCode description:** Merge two sorted singly linked lists into one sorted list and return its head.

**Algorithm:**

1. Use a dummy linked-list node and pointers to both input lists and the merged result.
2. Use a dummy node and repeatedly attach the smaller current node, advancing that list.
3. Append whichever list remains.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N + M)
**Space Complexity:** O(1)

```java
public ListNode mergeTwoLists(ListNode l1, ListNode l2) {
    ListNode dummy = new ListNode(0), current = dummy;
    while (l1 != null && l2 != null) {
        if (l1.val <= l2.val) { current.next = l1; l1 = l1.next; }
        else { current.next = l2; l2 = l2.next; }
        current = current.next;
    }
    current.next = (l1 != null) ? l1 : l2;
    return dummy.next;
}
```

---

## 🟠 Tier 2: Very High Frequency

### Q8. Reverse a String (without built-in reverse).
**LeetCode-style description:** Reverse the characters of a string in place (without returning a character array if an equivalent string method is required).

**Algorithm:**

1. Use a character array and two pointers, one from each end.
2. Convert to a character array, swap characters from both ends toward the middle, then return the constructed string.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(N)

```java
public String reverseString(String s) {
    char[] chars = s.toCharArray();
    int left = 0, right = chars.length - 1;
    while (left < right) {
        char temp = chars[left];
        chars[left++] = chars[right];
        chars[right--] = temp;
    }
    return new String(chars);
}
```

### Q9. Palindrome Check — Is a string the same forwards and backwards?
**LeetCode description:** Given a string, determine whether, after ignoring non-alphanumeric characters and case, it reads the same forward and backward.

**Algorithm:**

1. Use a character array (or string) and two inward-moving pointers.
2. Use two pointers.
3. Skip ignored characters, compare lower-case alphanumeric characters, and move inward until pointers meet.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1)

```java
public boolean isPalindrome(String s) {
    int left = 0, right = s.length() - 1;
    while (left < right) {
        while (left < right && !Character.isLetterOrDigit(s.charAt(left))) left++;
        while (left < right && !Character.isLetterOrDigit(s.charAt(right))) right--;
        if (Character.toLowerCase(s.charAt(left++)) != Character.toLowerCase(s.charAt(right--)))
            return false;
    }
    return true;
}
```

### Q10. Anagram Check — Do two strings have the same character frequencies?
**LeetCode description:** Given two strings, determine whether one is an anagram of the other.

**Algorithm:**

1. Use an integer frequency array of fixed size for the two strings.
2. If lengths differ, return false.
3. Increment counts for the first string and decrement counts for the second, then verify all counts are zero.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1) (fixed 26-char array)

```java
public boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) return false;
    int[] counts = new int[26];
    for (int i = 0; i < s.length(); i++) {
        counts[s.charAt(i) - 'a']++;
        counts[t.charAt(i) - 'a']--;
    }
    for (int c : counts) if (c != 0) return false;
    return true;
}
```

### Q11. First Non-Repeating Character in a String.
**LeetCode description:** Given a string, find the index of the first character that occurs exactly once. Return `-1` if no such character exists.

**Algorithm:**

1. Use an integer frequency array and a second pass over the string.
2. Count character frequencies in one pass, then scan the string from the beginning and return the first count of one.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1) (fixed 26-char array)

```java
public int firstUniqChar(String s) {
    int[] counts = new int[26];
    for (char c : s.toCharArray()) counts[c - 'a']++;
    for (int i = 0; i < s.length(); i++)
        if (counts[s.charAt(i) - 'a'] == 1) return i;
    return -1;
}
```

### Q12. Find the Middle of a Linked List (One Pass).
**LeetCode description:** Given the head of a singly linked list, return the middle node. For two middle nodes, return the second.

**Algorithm:**

1. Use a singly linked list with a slow pointer and a fast pointer.
2. Advance a slow pointer one node and a fast pointer two nodes.
3. When fast reaches the end, slow is on the required middle node.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1)

```java
public ListNode middleNode(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow;
}
```

### Q13. Binary Search in a Sorted Array.
**LeetCode description:** Given a sorted array and target value, find the target's index or return `-1` when it is absent.

**Algorithm:**

1. Use the sorted array plus left and right boundary indices.
2. Maintain inclusive left/right bounds and repeatedly inspect the middle.
3. Discard the half that cannot contain the target.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(log N)
**Space Complexity:** O(1)

```java
public int binarySearch(int[] arr, int target) {
    int left = 0, right = arr.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] == target) return mid;
        if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

### Q14. Longest Substring Without Repeating Characters (Sliding Window).
**LeetCode description:** Given a string, find the length of the longest substring containing no repeated characters.

**Algorithm:**

1. Use a hash map for the last seen position and left/right sliding-window boundaries.
2. Maintain a sliding window and the last index of each character.
3. Move the left boundary past a repeated character, then update the maximum window length.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(min(N, M)) — M is charset size

```java
public int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> map = new HashMap<>();
    int maxLen = 0;
    for (int j = 0, i = 0; j < s.length(); j++) {
        if (map.containsKey(s.charAt(j)))
            i = Math.max(map.get(s.charAt(j)) + 1, i);
        maxLen = Math.max(maxLen, j - i + 1);
        map.put(s.charAt(j), j);
    }
    return maxLen;
}
```

---

## 🟡 Tier 3: High Frequency

### Q15. Move Zeroes to the End of an Array (in-place).
**LeetCode description:** Move all zeroes to the end of an array while maintaining the relative order of nonzero values.

**Algorithm:**

1. Use the input array itself and a write index for nonzero values.
2. Compact nonzero values into the array prefix, then fill the remaining positions with zero.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1)

```java
public void moveZeroes(int[] nums) {
    int idx = 0;
    for (int num : nums)
        if (num != 0) nums[idx++] = num;
    while (idx < nums.length) nums[idx++] = 0;
}
```

### Q16. Find the Missing Number in [0..N].
**LeetCode description:** Given `n` distinct numbers in the range `[0, n]` with exactly one missing, find that missing number.

**Algorithm:**

1. Use integer variables for the expected range sum and the array sum.
2. Compute the range sum using `n(n + 1)/2`, subtract the array values, and return the difference.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1) — Uses Gauss formula

```java
public int missingNumber(int[] nums) {
    int n = nums.length;
    int expectedSum = n * (n + 1) / 2;
    int actualSum = 0;
    for (int num : nums) actualSum += num;
    return expectedSum - actualSum;
}
```

### Q17. Merge Two Sorted Arrays into One.
**LeetCode-style description:** Merge two sorted arrays into a single sorted array (the related LeetCode problem is “Merge Sorted Array,” where the first array has spare capacity).

**Algorithm:**

1. Use three array indices: one for each input and one for the result.
2. Use two read pointers and one result pointer, choose the smaller value, then copy remaining elements.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N + M)
**Space Complexity:** O(N + M)

```java
public int[] mergeArrays(int[] a, int[] b) {
    int[] result = new int[a.length + b.length];
    int i = 0, j = 0, k = 0;
    while (i < a.length && j < b.length)
        result[k++] = (a[i] <= b[j]) ? a[i++] : b[j++];
    while (i < a.length) result[k++] = a[i++];
    while (j < b.length) result[k++] = b[j++];
    return result;
}
```

### Q18. Maximum Depth (Height) of a Binary Tree.
**LeetCode description:** Given a binary tree root, return the number of nodes along the longest root-to-leaf path.

**Algorithm:**

1. Use the binary-tree recursion call stack to visit the left and right subtrees.
2. Recursively compute both subtree depths and return one plus the larger depth.
3. A null node has depth zero.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(H) — H = height of tree

```java
public int maxDepth(TreeNode root) {
    if (root == null) return 0;
    return Math.max(maxDepth(root.left), maxDepth(root.right)) + 1;
}
```

### Q19. Remove Duplicates from a Sorted Array (in-place).
**LeetCode description:** Modify a sorted array in place so each unique value appears once and return the number of unique values.

**Algorithm:**

1. Use the input array and one write index plus one scan index.
2. Keep one pointer for the last unique value and scan with another.
3. Copy a value only when it differs from the previous unique value.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1)

```java
public int removeDuplicates(int[] nums) {
    if (nums.length == 0) return 0;
    int i = 0;
    for (int j = 1; j < nums.length; j++)
        if (nums[j] != nums[i]) nums[++i] = nums[j];
    return i + 1;
}
```

### Q20. Intersection of Two Arrays.
**LeetCode description:** Given two arrays, return a result containing distinct values present in both. Output order is not specified.

**Algorithm:**

1. Use a hash set for the first array and another hash set for unique matches.
2. Store one array's values in a set, scan the second array, and add matches to a separate result set.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N + M)
**Space Complexity:** O(N)

```java
public int[] intersection(int[] nums1, int[] nums2) {
    Set<Integer> set = new HashSet<>();
    for (int n : nums1) set.add(n);
    Set<Integer> result = new HashSet<>();
    for (int n : nums2) if (set.contains(n)) result.add(n);
    return result.stream().mapToInt(Integer::intValue).toArray();
}
```

### Q21. Fibonacci Number (Iterative — O(1) Space).
**LeetCode description:** Given `n`, calculate `F(n)` using `F(0) = 0`, `F(1) = 1`, and `F(n) = F(n-1) + F(n-2)`.

**Algorithm:**

1. Use two variables that hold the previous two Fibonacci values.
2. Iteratively keep the previous two Fibonacci values and advance until `n`.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1)

```java
public int fib(int n) {
    if (n <= 1) return n;
    int a = 0, b = 1;
    for (int i = 2; i <= n; i++) {
        int temp = a + b;
        a = b;
        b = temp;
    }
    return b;
}
```

### Q22. Invert (Mirror) a Binary Tree.
**LeetCode description:** Given a binary tree root, invert the tree by swapping every node's left and right children.

**Algorithm:**

1. Use the binary-tree recursion call stack and swap each node children.
2. Recursively invert both subtrees and swap their returned roots.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(H)

```java
public TreeNode invertTree(TreeNode root) {
    if (root == null) return null;
    TreeNode temp = root.left;
    root.left = invertTree(root.right);
    root.right = invertTree(temp);
    return root;
}
```

### Q23. Binary Tree Level Order Traversal (BFS).
**LeetCode description:** Return the values of a binary tree by level, with one list per level.

**Algorithm:**

1. Use a FIFO queue containing the nodes of the current level.
2. Use a FIFO queue, process exactly the nodes currently in the queue, and append each level's children for the next iteration.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(N)

```java
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    while (!queue.isEmpty()) {
        int size = queue.size();
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        result.add(level);
    }
    return result;
}
```

### Q24. Validate a Binary Search Tree.
**LeetCode description:** Determine whether a binary tree is a valid binary search tree, where every left descendant is lower and every right descendant is higher.

**Algorithm:**

1. Use the binary-tree recursion call stack and minimum/maximum range variables.
2. Recursively carry valid exclusive `(min, max)` bounds.
3. Reject a node outside its bounds and narrow bounds for its subtrees.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(H)

```java
public boolean isValidBST(TreeNode root) {
    return validate(root, Long.MIN_VALUE, Long.MAX_VALUE);
}
private boolean validate(TreeNode node, long min, long max) {
    if (node == null) return true;
    if (node.val <= min || node.val >= max) return false;
    return validate(node.left, min, node.val) && validate(node.right, node.val, max);
}
```

---

## 🟢 Tier 4: Medium Frequency

### Q25. Find Max and Min in an Array (Single Pass).
**LeetCode-style description:** Find both the smallest and largest values in an array in a single pass (no exact canonical LeetCode problem for this standalone prompt).

**Algorithm:**

1. Use two variables for the minimum and maximum values.
2. Initialize both values from the first element, then update minimum and maximum for each subsequent element.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1)

```java
public int[] findMinMax(int[] arr) {
    int min = arr[0], max = arr[0];
    for (int i = 1; i < arr.length; i++) {
        if (arr[i] > max) max = arr[i];
        if (arr[i] < min) min = arr[i];
    }
    return new int[] { min, max };
}
```

### Q26. Factorial of a Number (Iterative).
**LeetCode-style description:** Calculate `n! = n × (n-1) × ... × 1` iteratively (this is a general programming prompt rather than an exact canonical LeetCode problem).

**Algorithm:**

1. Use an integer result variable and a loop from 2 to n.
2. Start with 1 and multiply by every integer from 2 through `n`.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1)

```java
public long factorial(int n) {
    long result = 1;
    for (int i = 2; i <= n; i++) result *= i;
    return result;
}
```

### Q27. Rotate an Array by K Positions.
**LeetCode description:** Rotate an array to the right by `k` steps.

**Algorithm:**

1. Use the input array and three reversal ranges.
2. Normalize `k` modulo the array length, then reverse the whole array, the first `k` elements, and the remaining elements.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1) — Three-reversal trick

```java
public void rotate(int[] nums, int k) {
    k %= nums.length;
    reverse(nums, 0, nums.length - 1);
    reverse(nums, 0, k - 1);
    reverse(nums, k, nums.length - 1);
}
private void reverse(int[] nums, int l, int r) {
    while (l < r) {
        int temp = nums[l]; nums[l++] = nums[r]; nums[r--] = temp;
    }
}
```

### Q28. Sort an Array of 0s, 1s, and 2s (Dutch National Flag).
**LeetCode description:** Given an array containing only 0, 1, and 2, sort it in place.

**Algorithm:**

1. Use the input array and low, middle, and high indices.
2. Maintain low, middle, and high pointers.
3. Place 0s left, 2s right, and advance across 1s.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1)

```java
public void sortColors(int[] nums) {
    int low = 0, mid = 0, high = nums.length - 1;
    while (mid <= high) {
        if (nums[mid] == 0) { swap(nums, low++, mid++); }
        else if (nums[mid] == 1) { mid++; }
        else { swap(nums, mid, high--); }
    }
}
private void swap(int[] a, int i, int j) {
    int t = a[i]; a[i] = a[j]; a[j] = t;
}
```

### Q29. Contains Duplicate — Check if any value appears twice.
**LeetCode description:** Given an integer array, determine whether any value appears at least twice.

**Algorithm:**

1. Use a hash set of values already seen.
2. Insert values into a set and return true as soon as insertion fails.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(N)

```java
public boolean containsDuplicate(int[] nums) {
    Set<Integer> seen = new HashSet<>();
    for (int num : nums)
        if (!seen.add(num)) return true;
    return false;
}
```

### Q30. Implement Stack using Two Queues.
**LeetCode description:** Implement a LIFO stack using only queue operations.

**Algorithm:**

1. Use one queue and move newly pushed values behind earlier values.
2. After adding a value, rotate the earlier elements behind it so the newest value becomes the queue front.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** Push O(N); Pop O(1)
**Space Complexity:** O(N)

```java
class MyStack {
    private Queue<Integer> queue = new LinkedList<>();

    public void push(int x) {
        queue.add(x);
        for (int i = 1; i < queue.size(); i++)
            queue.add(queue.remove());
    }
    public int pop() { return queue.remove(); }
    public int top() { return queue.peek(); }
    public boolean empty() { return queue.isEmpty(); }
}
```

### Q31. Implement Queue using Two Stacks.
**LeetCode description:** Implement a FIFO queue using only stack operations.

**Algorithm:**

1. Use one input stack and one output stack.
2. Push into an input stack.
3. When needed, move elements to an output stack to reverse their order, amortizing transfer cost.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** Amortised O(1) per operation
**Space Complexity:** O(N)

```java
class MyQueue {
    private Deque<Integer> in = new ArrayDeque<>(), out = new ArrayDeque<>();

    public void push(int x) { in.push(x); }
    public int pop() { shift(); return out.pop(); }
    public int peek() { shift(); return out.peek(); }
    public boolean empty() { return in.isEmpty() && out.isEmpty(); }

    private void shift() {
        if (out.isEmpty()) while (!in.isEmpty()) out.push(in.pop());
    }
}
```

### Q32. Merge Overlapping Intervals.
**LeetCode description:** Merge all overlapping intervals and return the resulting disjoint intervals.

**Algorithm:**

1. Use a result list (or linked list) and sorted interval objects.
2. Sort by start, then append a new interval or extend the previous interval when the next start is within its end.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N log N)
**Space Complexity:** O(N)

```java
public int[][] merge(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));
    LinkedList<int[]> merged = new LinkedList<>();
    for (int[] i : intervals) {
        if (merged.isEmpty() || merged.getLast()[1] < i[0])
            merged.add(i);
        else
            merged.getLast()[1] = Math.max(merged.getLast()[1], i[1]);
    }
    return merged.toArray(new int[0][]);
}
```

### Q33. Product of Array Except Self (without division).
**LeetCode description:** Return an array where each output value is the product of all input values except its corresponding input value.

**Algorithm:**

1. Use the result array and one running product variable for the right side.
2. Build left-prefix products in the result, then multiply by a right-running product in reverse.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1) (output array doesn't count)

```java
public int[] productExceptSelf(int[] nums) {
    int n = nums.length;
    int[] result = new int[n];
    result[0] = 1;
    for (int i = 1; i < n; i++)
        result[i] = result[i - 1] * nums[i - 1];  // left prefix products
    int right = 1;
    for (int i = n - 1; i >= 0; i--) {
        result[i] *= right;
        right *= nums[i];                           // right suffix products
    }
    return result;
}
```

### Q34. Reverse Words in a String.
**LeetCode description:** Reverse the word order in a string, remove leading/trailing spaces, and use one space between words.

**Algorithm:**

1. Use a string array/list of words and a StringBuilder.
2. Trim and split on whitespace, then append words from right to left.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(N)

```java
public String reverseWords(String s) {
    String[] words = s.trim().split("\\s+");
    StringBuilder sb = new StringBuilder();
    for (int i = words.length - 1; i >= 0; i--) {
        sb.append(words[i]);
        if (i > 0) sb.append(' ');
    }
    return sb.toString();
}
```

### Q35. Remove Nth Node From End of Linked List (One Pass).
**LeetCode description:** Remove the `n`th node from the end of a singly linked list and return its head.

**Algorithm:**

1. Use a dummy linked-list node plus slow and fast pointers.
2. Put fast `n + 1` edges ahead of a dummy/slow pair, advance both, then unlink slow's next node.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1)

```java
public ListNode removeNthFromEnd(ListNode head, int n) {
    ListNode dummy = new ListNode(0, head);
    ListNode fast = dummy, slow = dummy;
    for (int i = 0; i <= n; i++) fast = fast.next;
    while (fast != null) { fast = fast.next; slow = slow.next; }
    slow.next = slow.next.next;
    return dummy.next;
}
```

### Q36. Lowest Common Ancestor of a Binary Search Tree.
**LeetCode description:** Find the lowest common ancestor of two nodes in a binary search tree.

**Algorithm:**

1. Use a binary-search-tree pointer and the values of p and q.
2. Starting at the root, move left if both nodes are lower and right if both are higher.
3. Otherwise the current node is the split point.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(H)
**Space Complexity:** O(1) (iterative)

```java
public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    while (root != null) {
        if (p.val < root.val && q.val < root.val) root = root.left;
        else if (p.val > root.val && q.val > root.val) root = root.right;
        else return root;
    }
    return null;
}
```

---

## 🔵 Tier 5: Good to Know

### Q37. Check if a Number is Prime.
**LeetCode-style description:** Determine whether an integer is prime (this is a general number-theory prompt rather than an exact canonical LeetCode problem).

**Algorithm:**

1. Use a loop over candidate divisors and variables for the integer and divisor.
2. Reject values below 2 and test possible divisors efficiently up to the square root, with 2 and 3 special cases.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(√N)
**Space Complexity:** O(1)

```java
public boolean isPrime(int n) {
    if (n < 2) return false;
    if (n < 4) return true;
    if (n % 2 == 0 || n % 3 == 0) return false;
    for (int i = 5; i * i <= n; i += 6)
        if (n % i == 0 || n % (i + 2) == 0) return false;
    return true;
}
```

### Q38. Reverse an Integer.
**LeetCode description:** Reverse the digits of a signed 32-bit integer, returning 0 if the reversed value would overflow.

**Algorithm:**

1. Use a long or overflow-checked integer variable for the reversed digits.
2. Pop the least significant digit and build the reversed value using bounds checks or a long intermediate.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(log N)
**Space Complexity:** O(1)

```java
public int reverse(int x) {
    long reversed = 0;
    while (x != 0) {
        reversed = reversed * 10 + x % 10;
        x /= 10;
    }
    return (reversed > Integer.MAX_VALUE || reversed < Integer.MIN_VALUE) ? 0 : (int) reversed;
}
```

### Q39. Check if a Linked List is a Palindrome.
**LeetCode description:** Determine whether the values in a singly linked list form a palindrome.

**Algorithm:**

1. Use slow and fast linked-list pointers, then reverse the second half in place.
2. Find the middle, reverse the second half, and compare it node-by-node with the first half.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1) — Reverse second half, then compare

```java
public boolean isPalindrome(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }
    // Reverse second half
    ListNode prev = null;
    while (slow != null) { ListNode next = slow.next; slow.next = prev; prev = slow; slow = next; }
    // Compare
    ListNode left = head, right = prev;
    while (right != null) {
        if (left.val != right.val) return false;
        left = left.next; right = right.next;
    }
    return true;
}
```

### Q40. String Compression — "aabcccaaa" → "a2b1c3a3".
**LeetCode-style description:** Replace each consecutive run of characters with the character followed by its run length; return the original string if compression does not shorten it (related to LeetCode's String Compression).

**Algorithm:**

1. Use a StringBuilder and variables for the current character and run count.
2. Scan runs, append the character and count, and compare the result length with the input length.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(N)

```java
public String compress(String s) {
    StringBuilder sb = new StringBuilder();
    int i = 0;
    while (i < s.length()) {
        char ch = s.charAt(i);
        int count = 0;
        while (i < s.length() && s.charAt(i) == ch) { i++; count++; }
        sb.append(ch).append(count);
    }
    return sb.length() < s.length() ? sb.toString() : s;
}
```

### Q41. Climbing Stairs — How many distinct ways to reach the top?
**LeetCode description:** Given `n` stairs, count distinct ways to reach the top if each move advances 1 or 2 steps.

**Algorithm:**

1. Use two variables for the previous two stair-step totals.
2. Iteratively compute Fibonacci-like totals `ways[i] = ways[i-1] + ways[i-2]` using two variables.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1) — Same recurrence as Fibonacci

```java
public int climbStairs(int n) {
    if (n <= 2) return n;
    int a = 1, b = 2;
    for (int i = 3; i <= n; i++) {
        int temp = a + b;
        a = b;
        b = temp;
    }
    return b;
}
```

### Q42. Kth Largest Element in an Array.
**LeetCode description:** Find the `k`th largest element in an unsorted array.

**Algorithm:**

1. Use a min-heap containing at most k values.
2. Maintain a min-heap of size `k`.
3. After processing all values, the heap root is the `k`th largest.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N log K)
**Space Complexity:** O(K) — Min-Heap approach

```java
public int findKthLargest(int[] nums, int k) {
    PriorityQueue<Integer> minHeap = new PriorityQueue<>();
    for (int num : nums) {
        minHeap.offer(num);
        if (minHeap.size() > k) minHeap.poll();
    }
    return minHeap.peek();
}
```

### Q43. Search in Rotated Sorted Array.
**LeetCode description:** Search for a target in a sorted array that has been rotated at an unknown pivot.

**Algorithm:**

1. Use the rotated sorted array and left, right, and middle indices.
2. Each binary-search iteration identifies the sorted half.
3. If the target lies in that half, discard the other, otherwise discard the sorted half.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(log N)
**Space Complexity:** O(1)

```java
public int search(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) return mid;
        if (nums[left] <= nums[mid]) { // left half sorted
            if (target >= nums[left] && target < nums[mid]) right = mid - 1;
            else left = mid + 1;
        } else { // right half sorted
            if (target > nums[mid] && target <= nums[right]) left = mid + 1;
            else right = mid - 1;
        }
    }
    return -1;
}
```

### Q44. Number of Islands (BFS/DFS on a Grid).
**LeetCode description:** Given a grid of `'1'` land and `'0'` water cells, count the 4-directionally connected land islands.

**Algorithm:**

1. Use the grid itself plus a DFS recursion stack (or explicit stack) to mark land.
2. Scan the grid.
3. On unseen land, increment the count and DFS/BFS to mark the entire connected component.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(M × N)
**Space Complexity:** O(M × N)

```java
public int numIslands(char[][] grid) {
    int count = 0;
    for (int i = 0; i < grid.length; i++)
        for (int j = 0; j < grid[0].length; j++)
            if (grid[i][j] == '1') { dfs(grid, i, j); count++; }
    return count;
}
private void dfs(char[][] grid, int i, int j) {
    if (i < 0 || j < 0 || i >= grid.length || j >= grid[0].length || grid[i][j] != '1') return;
    grid[i][j] = '0';
    dfs(grid, i + 1, j); dfs(grid, i - 1, j);
    dfs(grid, i, j + 1); dfs(grid, i, j - 1);
}
```

### Q45. Coin Change — Minimum coins to make a target amount.
**LeetCode description:** Given coin denominations and an amount, return the fewest coins needed to make the amount or `-1` if impossible.

**Algorithm:**

1. Use a dynamic-programming array indexed by amount.
2. Build bottom-up minimum counts for every amount.
3. For each amount try each coin that fits and use `dp[amount-coin] + 1`.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(amount × N)
**Space Complexity:** O(amount) — DP

```java
public int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1);
    dp[0] = 0;
    for (int i = 1; i <= amount; i++)
        for (int coin : coins)
            if (coin <= i) dp[i] = Math.min(dp[i], dp[i - coin] + 1);
    return dp[amount] > amount ? -1 : dp[amount];
}
```

### Q46. Longest Consecutive Sequence.
**LeetCode description:** Find the length of the longest sequence of consecutive integers in an unsorted array.

**Algorithm:**

1. Use a hash set of all values and variables for sequence length.
2. Put values in a set, then only start counting sequences from values that have no predecessor.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(N)

```java
public int longestConsecutive(int[] nums) {
    Set<Integer> set = new HashSet<>();
    for (int n : nums) set.add(n);
    int longest = 0;
    for (int n : set) {
        if (!set.contains(n - 1)) { // start of a sequence
            int len = 1;
            while (set.contains(n + len)) len++;
            longest = Math.max(longest, len);
        }
    }
    return longest;
}
```

### Q47. Group Anagrams.
**LeetCode description:** Group strings that are anagrams of one another.

**Algorithm:**

1. Use a hash map from sorted-character key to a list of strings.
2. Sort each string's characters to create a canonical key, then append the original string to that key's list.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N × K log K)
**Space Complexity:** O(N × K) — K = max string length

```java
public List<List<String>> groupAnagrams(String[] strs) {
    Map<String, List<String>> map = new HashMap<>();
    for (String s : strs) {
        char[] chars = s.toCharArray();
        Arrays.sort(chars);
        String key = new String(chars);
        map.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
    }
    return new ArrayList<>(map.values());
}
```

### Q48. Find the Second Largest Element in an Array.
**LeetCode-style description:** Find the second-largest distinct element in an array (no exact canonical LeetCode problem for this standalone prompt).

**Algorithm:**

1. Use two variables for the largest and second-largest values.
2. Track largest and second-largest while scanning, updating both and ensuring the second value differs from the largest.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1)

```java
public int secondLargest(int[] arr) {
    int first = Integer.MIN_VALUE, second = Integer.MIN_VALUE;
    for (int num : arr) {
        if (num > first) { second = first; first = num; }
        else if (num > second && num != first) second = num;
    }
    return second; // Integer.MIN_VALUE if no second largest exists
}
```

### Q49. Trapping Rain Water.
**LeetCode description:** Given an elevation map array, compute how much rain water the bars can trap.

**Algorithm:**

1. Use two array pointers, two maximum-height variables, and a water-total variable.
2. Move from both ends with running left/right maximums.
3. Add trapped height on the side whose boundary is smaller.
4. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
5. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N)
**Space Complexity:** O(1) — Two-pointer approach

```java
public int trap(int[] height) {
    int left = 0, right = height.length - 1;
    int leftMax = 0, rightMax = 0, water = 0;
    while (left < right) {
        if (height[left] < height[right]) {
            leftMax = Math.max(leftMax, height[left]);
            water += leftMax - height[left++];
        } else {
            rightMax = Math.max(rightMax, height[right]);
            water += rightMax - height[right--];
        }
    }
    return water;
}
```

### Q50. Longest Palindromic Substring (Expand Around Center).
**LeetCode description:** Given a string, return its longest palindromic substring.

**Algorithm:**

1. Use two character indices for each center and variables for the longest palindrome bounds.
2. For every position, expand around both odd and even centers and retain the longest palindrome found.
3. Keep repeating the main step until the loop or recursion has finished, then return the answer found.
4. This works because each step keeps the information needed for the remaining input, and the final result uses all processed input.

**Time Complexity:** O(N²)
**Space Complexity:** O(1)

```java
public String longestPalindrome(String s) {
    int start = 0, end = 0;
    for (int i = 0; i < s.length(); i++) {
        int len1 = expand(s, i, i);     // odd length
        int len2 = expand(s, i, i + 1); // even length
        int len = Math.max(len1, len2);
        if (len > end - start) {
            start = i - (len - 1) / 2;
            end = i + len / 2;
        }
    }
    return s.substring(start, end + 1);
}
private int expand(String s, int l, int r) {
    while (l >= 0 && r < s.length() && s.charAt(l) == s.charAt(r)) { l--; r++; }
    return r - l - 1;
}
```
