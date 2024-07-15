# Trees
## Binary Tree
### **Main Properties:**
* Each node has a maximum of two children (left and right).
* The left child has a value less than the parent node, and the right child has a value greater.
### **Main Operations:**
* **Insertion:** Find the correct place for the new node following the order rules.
* **Deletion:** Three cases - node has no children, node has one child, node has two children.
* **Search:** Start from the root and move left or right depending on the value.

## AVL Tree
### **Main Properties:**
* A self-balancing binary search tree.
* The height difference of subtrees for any node is at most 1.
### **Main Operations:**
* **Insertion:** Insert like in a binary tree, then balance the tree using rotations (right, left, right-left, left-right).
* **Deletion:** After deleting a node, balancing is also required.

## Red-Black Tree
### **Main Properties:**
* Each node has a color (red or black).
* The root is always black.
* Red nodes cannot have red children (red-black rule).
* All paths from the root to the leaves contain the same number of black nodes.
### **Main Operations:**
* **Insertion:** Insert like in a binary tree, then adjust colors and balance the tree.
* **Deletion:** Delete the node, then adjust colors and balance the tree.

## Comparative Analysis of Trees:
| Property                            | Binary Tree     | AVL Tree                 | Red-Black Tree            |
|-------------------------------------|-----------------|--------------------------|---------------------------|
| Balancing                           | No              | Automatic (strict)       | Automatic (less strict)   |
| Insertion Time                      | O(log n)        | O(log n)                 | O(log n)                  |
| Deletion Time                       | O(log n)        | O(log n)                 | O(log n)                  |
| Search Time                         | O(log n)        | O(log n)                 | O(log n)                  |
| Extra Memory for Information        | No              | Height of each node      | Color of each node        |

# Graph Algorithms
## BFS
### **Main Properties:**
* Breadth-First Search.
* Uses a queue.
* Traverses level by level starting from a node.
### **Main Operations:**
* **Initialization:** Put the starting node in the queue.
* **Visitation:** Dequeue a node, visit its neighbors, add unvisited neighbors to the queue.

## DFS
### **Main Properties:**
* Depth-First Search.
* Uses a stack (recursive call or explicit stack).
* Traverses as deep as possible along each path before backtracking.
### **Main Operations:**
* **Initialization:** Put the starting node in the stack.
* **Visitation:** Pop a node from the stack, visit its neighbors, add unvisited neighbors to the stack.

## Comparative Analysis:
| Property                            | BFS                                   | DFS                       |
|-------------------------------------|---------------------------------------|---------------------------|
| Data Structure Used                 | Queue                                 | Stack                     |
| Execution Time                      | O(V + E)                              | O(V + E)                  |
| Memory                              | O(V)                                  | O(V)                      |
| Application                         | Shortest path search, level search    | Tree traversal, path search|

# Sorting Algorithms
## Quicksort
### **Main Properties:**
* Divides the array into subarrays with elements less and greater than the pivot.
* Recursively sorts the subarrays.
### **Main Operations:**
* **Pivot Selection.**
* **Partitioning:** Rearrange elements so that elements less than the pivot go left, and greater elements go right.
* **Recursive Sorting of Subarrays.**

## Mergesort
### **Main Properties:**
* Divides the array in half until single elements are obtained.
* Merges sorted subarrays into one.
### **Main Operations:**
* **Division:** Split the array in half.
* **Merging:** Combine two sorted arrays into one.

## Comparative Analysis:
| Property                            | Quicksort                             | Mergesort                  |
|-------------------------------------|---------------------------------------|----------------------------|
| Execution Time (average)            | O(n log n)                            | O(n log n)                 |
| Execution Time (worst)              | O(n^2)                                | O(n log n)                 |
| Memory                              | O(log n)                              | O(n)                       |
| Application                         | In-memory quick sorting               | Sorting large arrays       |

# Optimization Algorithms
## Knapsack Problem
### **Main Properties:**
* Solves the problem of optimally selecting items in a knapsack.
* Maximizes the total value of items within a weight limit.
### **Main Operations:**
* **Dynamic Programming:** Table to store intermediate results.
* **Item Selection:** Iterate through items and update the table.

## Longest Common Subsequence Problem
### **Main Properties:**
* Finds the longest common subsequence of two strings.
* Uses dynamic programming.
### **Main Operations:**
* **Table:** Two-dimensional table to store the length of the LCS.
* **Table Filling:** Iterate through string elements and update the table.