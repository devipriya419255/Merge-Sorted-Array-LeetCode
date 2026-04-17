# Merge-Sorted-Array-LeetCode

"C implementation of LeetCode #88: Merge Sorted Array using a Two-Pointer technique from back-to-front. Optimized for $O(m+n)$ time and $O(1)$ space."

## 🧩 LeetCode 88: Merge Sorted Array (C Solution)

A highly efficient solution for merging two pre-sorted arrays into one, utilizing the empty space at the end of the first array to maintain a sorted order in-place without using extra memory.

## 📖 Problem Description

You are given two integer arrays `nums1` and `nums2`, sorted in non-decreasing order, and two integers `m` and `n`, representing the number of elements in `nums1` and `nums2` respectively. 

Merge `nums1` and `nums2` into a single array sorted in non-decreasing order. The final sorted array should be stored inside the array `nums1`.

### Example
- **Input:** `nums1 = [1,2,3,0,0,0], m = 3, nums2 = [2,5,6], n = 3`
- **Output:** `[1,2,2,3,5,6]`
- **Explanation:** The arrays we are merging are `[1,2,3]` and `[2,5,6]`. The result is stored in `nums1`.

## 🛠️ Technical Approach

This solution employs a **Three-Pointer Strategy** working from the **back of the arrays** to the front:

1. **Pointers**: 
   - `p1`: Points to the last initialized element in `nums1` (index `m-1`).
   - `p2`: Points to the last element in `nums2` (index `n-1`).
   - `p`: Points to the very end of `nums1` (index `m+n-1`).
2. **Reverse Merge**: By comparing elements from the end and placing the larger value at index `p`, we ensure that we never overwrite elements in `nums1` that still need to be compared.
3. **Clean Up**: If `nums2` still has elements after `nums1` is exhausted, they are copied into the remaining front slots.

## 📊 Complexity Analysis

- **Time Complexity:** $O(m + n)$ — We visit each element from both arrays exactly once.
- **Space Complexity:** $O(1)$ — The merge is performed entirely in-place within the existing `nums1` allocation.

## 🚀 How to Run

1. Save the code as `merge_array.c`.
2. Compile using gcc:
   ```bash
   gcc -O3 merge_array.c -o merge
