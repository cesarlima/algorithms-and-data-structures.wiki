# Binary Heaps

## What is a Binary Heap?

A binary heap is a complete binary tree that satisfies the heap property. It is similar to a binary search tree (BST) but follows different rules. There are two types of binary heaps: **max binary heap** and **min binary heap**.

- **Max Binary Heap:** In a max binary heap, the value of each parent node is greater than or equal to the values of its child nodes. The largest element is always at the root of the tree.
- **Min Binary Heap:** In a min binary heap, the value of each parent node is less than or equal to the values of its child nodes. The smallest element is always at the root of the tree.

## Max Binary Heap

A max binary heap is structured such that the largest elements are always found from top to bottom. This means that:

- The root node contains the maximum value in the heap.
- Every parent node has a value greater than or equal to its children.
- It is a complete binary tree, meaning all levels of the tree are fully filled except possibly for the last level, which is filled from left to right.

Binary heaps are often implemented using arrays or lists, where the children of the node at index `i` are located at indices `2i + 1` (left child) and `2i + 2` (right child).
