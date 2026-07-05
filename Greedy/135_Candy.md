# 135. Candy

## Problem

There are `n` children standing in a line. Each child has a rating.

Rules:

1. Every child must get at least `1` candy.
2. A child with a higher rating than an adjacent child must get more candies than that adjacent child.

Return the minimum number of candies required.

---

## Pattern

**Greedy**

This problem is greedy because each child depends only on adjacent children.

For every index `i`, we need to satisfy:

```txt
ratings[i] > ratings[i - 1]  => candies[i] > candies[i - 1]
ratings[i] > ratings[i + 1]  => candies[i] > candies[i + 1]
```

So a child may need extra candies because of:

```txt
left neighbor
right neighbor
or both
```

---

# Approach 1: Two Arrays

## Intuition

We use two passes.

### Left to Right

This pass satisfies the condition with the left neighbor.

```txt
If ratings[i] > ratings[i - 1],
then candies[i] should be candies[i - 1] + 1
```

### Right to Left

This pass satisfies the condition with the right neighbor.

```txt
If ratings[i] > ratings[i + 1],
then candies[i] should be candies[i + 1] + 1
```

For each child, final candies should be:

```txt
max(left[i], right[i])
```

because both left-side and right-side conditions must be satisfied.

---

## Code

```cpp
class Solution {
public:
    int candy(vector<int>& ratings) {
        int n = ratings.size();

        vector<int> left(n, 1);
        vector<int> right(n, 1);

        // Left to right pass
        for (int i = 1; i < n; i++) {
            if (ratings[i] > ratings[i - 1]) {
                left[i] = left[i - 1] + 1;
            }
        }

        // Right to left pass
        for (int i = n - 2; i >= 0; i--) {
            if (ratings[i] > ratings[i + 1]) {
                right[i] = right[i + 1] + 1;
            }
        }

        int sum = 0;

        for (int i = 0; i < n; i++) {
            sum += max(left[i], right[i]);
        }

        return sum;
    }
};
```

---

## Dry Run

```txt
ratings = [1, 2, 3, 2, 1]
```

Left pass:

```txt
ratings: 1 2 3 2 1
left:    1 2 3 1 1
```

Right pass:

```txt
ratings: 1 2 3 2 1
right:   1 1 3 2 1
```

Final candies:

```txt
max:     1 2 3 2 1
```

Answer:

```txt
9
```

---

## Complexity

```txt
Time Complexity: O(n)
Space Complexity: O(n)
```

---

# Approach 2: Slope Greedy / O(1) Space

## Intuition

Instead of storing candies for every child, observe the ratings as slopes.

There can be three cases:

```txt
Increasing slope
Flat area
Decreasing slope
```

Example:

```txt
ratings = [1, 2, 3, 2, 1]
```

This looks like:

```txt
1 -> 2 -> 3 -> 2 -> 1
     up  up  down down
```

Candies should be:

```txt
1 2 3 2 1
```

The highest point is the **peak**.

The important trick:

```txt
If the decreasing slope is longer than the increasing slope,
then the peak needs extra candies.
```

---

## Code

```cpp
class Solution {
public:
    int candy(vector<int>& ratings) {
        int n = ratings.size();

        int i = 1;
        int sum = 1; // first child gets 1 candy

        while (i < n) {

            // Equal ratings do not need extra candies
            if (ratings[i] == ratings[i - 1]) {
                sum++;
                i++;
                continue;
            }

            // Increasing slope
            int peak = 1;

            while (i < n && ratings[i] > ratings[i - 1]) {
                peak++;
                sum += peak;
                i++;
            }

            // Decreasing slope
            int down = 1;

            while (i < n && ratings[i] < ratings[i - 1]) {
                sum += down;
                down++;
                i++;
            }

            // If decreasing slope is longer than increasing slope,
            // peak needs extra candies
            if (down > peak) {
                sum += down - peak;
            }
        }

        return sum;
    }
};
```

---

## Why `down > peak` Is Needed

Consider:

```txt
ratings = [1, 2, 3, 2, 1, 0]
```

Increasing side gives:

```txt
1 2 3
```

So:

```txt
peak = 3
```

But the decreasing part is longer:

```txt
3 -> 2 -> 1 -> 0
```

For this decreasing part, candies should be:

```txt
4 3 2 1
```

So the peak must become `4`, not `3`.

That is why we do:

```cpp
if (down > peak) {
    sum += down - peak;
}
```

---

## Complexity

```txt
Time Complexity: O(n)
Space Complexity: O(1)
```

---

# Edge Cases

## Case 1

```txt
ratings = [1, 2, 2]
```

Correct candies:

```txt
1 2 1
```

Answer:

```txt
4
```

Reason:

Equal ratings do not need different candies.

---

## Case 2

```txt
ratings = [1, 0, 2]
```

Correct candies:

```txt
2 1 2
```

Answer:

```txt
5
```

---

## Case 3

```txt
ratings = [1, 3, 4, 5, 2]
```

Correct candies:

```txt
1 2 3 4 1
```

Answer:

```txt
11
```

---

## Case 4

```txt
ratings = [5, 4, 3, 2, 1]
```

Correct candies:

```txt
5 4 3 2 1
```

ratings = [1, 2, 2]
```

Correct candies:

```txt
1 2 1
```

Answer:

```txt
4
```

Reason:

Equal ratings do not need different candies.

---

## Case 2

```txt
ratings = [1, 0, 2]
```

Correct candies:

```txt
2 1 2
```

Answer:

```txt
5
```

---

## Case 3

```txt
ratings = [1, 3, 4, 5, 2]
```

Correct candiesAnswer:

```txt
15
```

This is a pure decreasing slope.

---

## Case 5

```txt
ratings = [1, 2, 3, 2, 1]
```

Correct candies:

```txt
1 2 3 2 1
```

Answer:

```txt
9
```

This is a mountain pattern.

---

# Common Mistakes

## Mistake 1: Only Doing Left to Right

This fails for decreasing arrays.

Example:

```txt
ratings = [5, 4, 3, 2, 1]
```

Only left-to-right gives:

```txt
1 1 1 1 1
```

But correct answer is:

```txt
5 4 3 2 1
```

---

## Mistake 2: Handling Equal Ratings Incorrectly

For equal ratings:

```txt
ratings[i] == ratings[i - 1]
```

There is no condition that candies must be different.

Example:

```txt
ratings = [1, 2, 2]
```

Correct candies:

```txt
1 2 1
```

Not:

```txt
1 2 2
```

---

## Mistake 3: Forgetting Peak Adjustment

In the O(1) slope method, if the decreasing slope is longer than the increasing slope, the peak must increase.

This is handled by:

```cpp
if (down > peak) {
    sum += down - peak;
}
```

---

# Interview Explanation

The problem can be solved greedily because each child only depends on adjacent children.

A simple solution is to use two arrays.

First, we move from left to right and satisfy the condition for children having a higher rating than their left neighbor.

Then, we move from right to left and satisfy the condition for children having a higher rating than their right neighbor.

For every child, we take the maximum of both requirements because both neighbor conditions must hold.

This gives the minimum valid candies.

The space can be optimized to O(1) by treating the ratings as increasing and decreasing slopes. We count the increasing slope as the peak and then count the decreasing slope. If the decreasing slope is longer than the peak, we add extra candies to the peak.

---

# Revision Summary

```txt
Two-array method:

Left pass handles left neighbor.
Right pass handles right neighbor.
Answer is sum of max(left[i], right[i]).


Slope method:

Count increasing slope.
Count decreasing slope.
Fix peak if decreasing slope is longer.
```

---

# Which Approach To Use In Interview?

First explain the **two-array approach** because it is clean, easy to prove, and less error-prone.

Then mention:

```txt
This can be optimized to O(1) space using slope counting.
```

That shows both correctness and optimization.

---

# Final Code To Remember

## Safer Interview Code

```cpp
class Solution {
public:
    int candy(vector<int>& ratings) {
        int n = ratings.size();

        vector<int> left(n, 1);
        vector<int> right(n, 1);

        for (int i = 1; i < n; i++) {
            if (ratings[i] > ratings[i - 1]) {
                left[i] = left[i - 1] + 1;
            }
        }

        for (int i = n - 2; i >= 0; i--) {
            if (ratings[i] > ratings[i + 1]) {
                right[i] = right[i + 1] + 1;
            }
        }

        int ans = 0;

        for (int i = 0; i < n; i++) {
            ans += max(left[i], right[i]);
        }

        return ans;
    }
};
```

---

## Optimized Code

```cpp
class Solution {
public:
    int candy(vector<int>& ratings) {
        int n = ratings.size();

        int i = 1;
        int sum = 1;

        while (i < n) {
            if (ratings[i] == ratings[i - 1]) {
                sum++;
                i++;
                continue;
            }

            int peak = 1;

            while (i < n && ratings[i] > ratings[i - 1]) {
                peak++;
                sum += peak;
                i++;
            }

            int down = 1;

            while (i < n && ratings[i] < ratings[i - 1]) {
                sum += down;
                down++;
                i++;
            }

            if (down > peak) {
                sum += down - peak;
            }
        }

        return sum;
    }
};
```

---

# One-Line Memory Trick

```txt
Candy = satisfy left side + satisfy right side + take maximum.
Optimized version = count uphill + count downhill + fix peak.
```
