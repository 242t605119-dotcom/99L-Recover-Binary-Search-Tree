# LeetCode 99 – Recover Binary Search Tree

## Problem

You are given the root of a Binary Search Tree where exactly two nodes have been swapped by mistake.

Recover the tree without changing its structure.

## Example

### Input

```text
root = [1,3,null,null,2]
```

### Output

```text
[3,1,null,null,2]
```

The values `1` and `3` were swapped, so they need to be corrected.

## Approach

I use **Inorder Traversal**.

A valid Binary Search Tree produces values in increasing order during inorder traversal.

While traversing:

1. Keep track of the previous node.
2. If the current node is smaller than the previous node, a violation is found.
3. Store the incorrect nodes.
4. After traversal, swap their values.

This fixes the BST without changing its structure.

## Complexity

* **Time Complexity:** `O(N)`
* **Space Complexity:** `O(H)`

Here, `H` is the height of the tree.

## Language

**Python**

## LeetCode

**Problem:** 99. Recover Binary Search Tree
**Difficulty:** Medium
**Topic:** Tree, Binary Search Tree, DFS, Inorder Traversal

## Author

T.Nandhini
