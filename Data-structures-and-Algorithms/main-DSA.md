# Data Structures and Algorithms

## Contents

1. [Introduction to Data Structures](#1-introduction-to-data-structures)

   * [What Is a Data Structure?](#what-is-a-data-structure)

   * [Importance of Data Structures in Programming](#importance-of-data-structures-in-programming)

   * [Real-World Applications](#real-world-applications)

   * [Classification of Data Structures](#classification-of-data-structures)

2. [Complexity Analysis in Data Structures](#2-complexity-analysis-in-data-structures)

   * [Time and Space Complexity](#time-and-space-complexity)

   * [Big O Notation](#big-o-notation)

3. [Linear Data Structures](#3-linear-data-structures)

   * [Arrays and Contiguous Storage](#arrays-and-contiguous-storage)

   * [Linked Lists](#linked-lists)

   * [Stacks](#stacks)

   * [Queues](#queues)

4. [Non-Linear Data Structures](#4-non-linear-data-structures)

   * [Overview of Non-Linear Data Structures](#overview-of-non-linear-data-structures)

   * [Graphs](#graphs)

5. [Hash Tables](#5-hash-tables)

   * [Concept of Hash Tables](#concept-of-hash-tables)

   * [Hash Functions and Their Importance](#hash-functions-and-their-importance)

   * [Collision Resolution Strategies](#collision-resolution-strategies)

   * [FBI Example: Retrieving Case Records](#fbi-example-retrieving-case-records)

6. [Essential Algorithms](#6-essential-algorithms)

   * [Linear Search and Binary Search](#linear-search-and-binary-search)

   * [Breadth-First Search (BFS) and Depth-First Search (DFS)](#breadth-first-search-bfs-and-depth-first-search-dfs)

# 1. Introduction to Data Structures

## What Is a Data Structure?

A **data structure** is a specialized layout for organizing, storing, and managing data in a computer's memory so that it can be accessed and modified efficiently.

Think of it as a physical container or filing system designed for specific types of information. Just as you would store clothes in a wardrobe, documents in a filing cabinet, and tools in a toolbox, you choose specific data structures based on how you intend to search, sort, and update your data.

Without data structures, programs would treat memory as an unstructured block of bytes, making even simple operations like searching or sorting excruciatingly slow.

## Importance of Data Structures in Programming

Choosing the right data structure directly impacts software performance, scalability, and resource usage. A well-chosen data structure provides four primary advantages:

* **Saves Memory:** Utilizes space efficiently to minimize memory overhead and prevent wasteful allocations.

* **Speeds Things Up:** Dramatically reduces execution time and computational steps for retrieving or updating information.

* **Organizes Data:** Keeps relationships between data points clean, intuitive, and easy to maintain.

* **Supports Complex Tasks:** Enables advanced operations like pathfinding, transaction logging, network routing, and real-time query processing.

## Real-World Applications

Data structures organize information efficiently, and different structures suit different tasks.

### 1. Organizing Case Records — Hash Tables

Imagine a fictional FBI analyst searching for a case using its unique identification number. A **hash table** allows the analyst to retrieve the associated record efficiently using its exact ID. This is an example of exact-key data retrieval, not facial recognition or biometric matching.

### 2. Investigating Connections — Graphs

An investigation may involve relationships between fictional individuals, locations, and events. A **graph** can represent these relationships:

* **Nodes** represent individuals or locations.

* **Edges** represent connections between them.

Algorithms such as Breadth-First Search (BFS) and Depth-First Search (DFS) can then explore the graph systematically.

### 3. Managing Tasks — Stacks and Queues

Different tasks require different processing orders:

* **Stack (LIFO):** Useful when exploring a path and backtracking, as in DFS.

* **Queue (FIFO):** Useful when processing tasks in arrival order, as in BFS.

These examples demonstrate how choosing the right data structure supports efficient problem-solving.

## Classification of Data Structures

Data structures can be divided into two main organizational categories: **Linear** and **Non-Linear**.

### 1. Linear Data Structures

Linear data structures organize elements in a sequence:

* **Array:** Stores elements in indexed positions.

* **Linked List:** Connects elements using references (pointers).

* **Stack:** Follows Last-In, First-Out (LIFO).

* **Queue:** Follows First-In, First-Out (FIFO).

### 2. Static vs. Dynamic Storage

Static and dynamic describe how storage is allocated or managed, not whether a structure follows LIFO or FIFO:

* **Fixed-size storage:** Has a predetermined capacity.

* **Dynamically growing storage:** Can expand as more elements are added, subject to available memory.

> **Important:** Stacks and queues can be implemented using arrays or linked lists. They are not automatically dynamic.

### 3. Non-Linear Data Structures

Non-linear structures represent relationships that do not follow a single sequence:

* **Trees:** Organize information hierarchically.

* **Graphs:** Connect nodes through edges.

Graphs are explored further below when introducing **Breadth-First Search (BFS)** and **Depth-First Search (DFS)**.

### Data Structure Classification Diagram

![Classification of data structures](../assets/Drawn/Data%20Structure/01.png)

> **Key Distinction:** Linear versus non-linear describes organization. Fixed-size versus dynamically growing describes storage allocation. Stacks and queues can use either type of underlying storage.

# 2. Complexity Analysis in Data Structures

## Time and Space Complexity

When evaluating an algorithm or data structure, we measure efficiency using two parameters:

* **Time Complexity:** Quantifies the total time or computational steps required by an algorithm as a function of the input size $n$.

* **Space Complexity:** Quantifies the amount of working memory or storage space required by an algorithm as a function of the input size $n$.

## Big O Notation

**Big O** notation describes an **asymptotic upper bound** on how an algorithm's time or memory usage grows as the input size increases.

Although Big O is commonly used to describe worst-case complexity, it does not automatically mean "worst case." It can describe the growth rate of best-case, average-case, or worst-case resource usage, depending on what is being analyzed.

For example, $O(1)$ means the amount of work stays bounded by a constant as the input grows—it does **not** mean an operation always takes the exact same number of milliseconds in real-world wall time.

![Big O notation](../assets/Drawn/Data%20Structure/02.png)

### 1. Constant Time: $O(1)$

The amount of work remains bounded regardless of dataset size.

* **Example:** Accessing an array element by its index, or popping an element from a stack.

### 2. Logarithmic Time: $O(\log n)$

The execution time grows logarithmically relative to the input size; each step reduces the remaining problem size by a constant factor (typically half).

* **Example:** Binary Search on a sorted array.

### 3. Linear Time: $O(n)$

Execution time scales directly and linearly with the number of input items $n$.

* **Example:** Iterating through an unsorted array to find a specific element.

### 4. Linearithmic Time: $O(n \log n)$

Slightly slower than linear time, typical of optimal comparison-based sorting algorithms.

* **Example:** Merge Sort, and Quicksort in its average case (Quicksort can take $O(n^2)$ in the worst case).

### 5. Quadratic Time: $O(n^2)$

Execution time scales quadratically with input size, often caused by nested loops over the data.

* **Example:** Bubble Sort, Insertion Sort, and Selection Sort.

### Complexity Summary Matrix

| Notation | Name | Growth Rate | Typical Example | 
| ----- | ----- | ----- | ----- | 
| $O(1)$ | Constant | Independent of $n$ | Array index lookup, stack push/pop | 
| $O(\log n)$ | Logarithmic | Halves problem each step | Binary search | 
| $O(n)$ | Linear | Proportional to $n$ | Linear search | 
| $O(n \log n)$ | Linearithmic | Slightly worse than linear | Merge sort | 
| $O(n^2)$ | Quadratic | Proportional to $n^2$ | Bubble sort, nested loops | 

![complexity summary matrix](../assets/Image_20261021212451_195_156.jpg)

# 3. Linear Data Structures

## Arrays and Contiguous Storage

An **array** is a collection of elements stored at contiguous memory locations, where each item can be accessed directly using an integer index.

### Why Contiguous Memory Matters

In a fixed-length array, elements of the same size are stored next to one another in memory. This is called **contiguous memory allocation**.

For example, imagine an array containing four fictional FBI case IDs:

![Arrays illustration table](../assets/Drawn/Data%20Structure/03.png)

Assume each ID occupies $4$ bytes and the first element begins at memory address $1000$. To access the element at index $2$, the computer calculates its address directly:

$$
\text{Address} = 1000 + (2 \times 4) = 1008
$$

```
Index:    0      1      2      3      4
       ┌──────┬──────┬──────┬──────┬──────┐
Data:  │  10  │  20  │  30  │  40  │  50  │
       └──────┴──────┴──────┴──────┴──────┘
Memory: 0x100  0x104  0x108  0x10C  0x110

```

* **Fast Access:** The location of an element can be calculated directly from its index, giving $O(1)$ indexed access.

* **Cache Efficiency:** Elements occupy consecutive memory locations, which improves hardware cache locality.

* **Insertion/Deletion Limitation:** Inserting or deleting an element in the middle requires shifting subsequent elements, taking $O(n)$ time.

> **Important Distinction:** Accessing a known array index is $O(1)$, whereas searching an unsorted array for a particular value generally takes $O(n)$ time.

### Core Characteristics

* **Contiguous Memory:** All elements are stored side by side in computer memory.

* **Fixed Size (Static Arrays):** Dimensions are declared upfront and cannot grow or shrink without allocating a new block.

* **Direct Addressing:** $\text{Address} = \text{Base Address} + (i \times \text{Element Size})$.

### Core Operations

* **Access:** $O(1)$ — Immediate retrieval via index calculation.

* **Search:** $O(n)$ — Linear traversal required for unsorted arrays.

* **Insertion:** $O(n)$ — Requires shifting subsequent elements rightward.

* **Deletion:** $O(n)$ — Requires shifting subsequent elements leftward.

> **Check Yourself.** If an array begins at address $2000$ and each element occupies $4$ bytes, what is the address of index $3$?
>
> **Answer:** $2000 + (3 \times 4) = 2012$.

## Linked Lists

A **linked list** is a linear data structure made up of individual elements called **nodes**. Each node stores data and, in a singly linked list, a reference (pointer) to the next node.

Unlike arrays, linked-list nodes do not need to occupy consecutive memory locations. Instead, pointers connect them in sequence. For example, a fictional FBI investigation could use a linked list to track case records, where each node holds a case ID and a reference to the next record.

![linked list](../assets/Drawn/Data%20Structure/04.png)

For this module, we focus on **singly linked lists**, though other variations exist:

1. **Singly Linked List:** Nodes contain a data field and a single forward pointer.

2. **Doubly Linked List:** Nodes contain two pointers—one pointing to the next node and one pointing to the previous node.

3. **Circular Linked List:** The final node's pointer references the head node rather than pointing to `Null`.

### Advantages and Limitations Compared with Arrays

**Advantages:**

* **Flexible Size:** Linked lists can grow or shrink by adding or removing nodes without reallocating one contiguous memory block.

* **Efficient Insertion:** Inserting a node takes $O(1)$ time once the target position and preceding node reference are known.

* **Efficient Deletion:** Removing a node takes $O(1)$ time once the preceding node reference is available.

**Limitations:**

* **Slower Access:** Finding an element by position requires traversing nodes one by one from the head, taking $O(n)$ time.

* **Extra Memory:** Each node requires extra memory to store one or more pointers.

* **Traversal Overhead:** Locating a target node still takes $O(n)$ even if the pointer update itself is $O(1)$.

> **Important:** In a singly linked list, deleting a node generally requires access to the preceding node so its `next` pointer can be updated.

> **Check Yourself.** An array and a linked list both contain $100$ fictional case records. Which structure is generally faster for directly accessing the record at index $50$?
>
> **Answer:** The array, because it provides $O(1)$ access by index. A linked list requires $O(n)$ traversal.

## Stacks

A **stack** is a linear data structure that follows the **Last-In, First-Out (LIFO)** principle: the last item added is the first item removed.

Stacks can be implemented using arrays or linked lists. Their defining feature is the LIFO access rule, not whether their storage is static or dynamic.

![stacks illustration](../assets/Drawn/Data%20Structure/05.png)

### FBI Example: Investigating Leads

Imagine an investigator places three fictional case leads onto a stack:

1. Lead A is pushed.

2. Lead B is pushed.

3. Lead C is pushed.

Because stacks follow LIFO, the investigator processes **Lead C first**, followed by **B**, and then **A**.

* **Connection to Algorithms:** Depth-First Search (DFS) uses a stack (explicitly or via recursion) to explore one path before backtracking.

### Primary Operations

* **Push:** Inserts a new element onto the top of the stack — $O(1)$.

* **Pop:** Removes and returns the top element — $O(1)$.

* **Peek / Top:** Inspects the top element without removing it — $O(1)$.

### Real-World Applications

* Undo/Redo mechanisms in text editors.

* Back/Forward browser history management.

* Function call stack management in programming language runtimes.

> **Check Yourself.** If A, B, and C are pushed onto a stack in that order, which item is popped first?
>
> **Answer:** C, because it was added last.

## Queues

A **queue** is a linear data structure that follows the **First-In, First-Out (FIFO)** principle: the first item added is the first item removed.

Like stacks, queues can be implemented using arrays or linked lists, and are defined by their FIFO ordering.

### FBI Example: Processing Evidence

Imagine three fictional evidence records arrive in this order:

1. Evidence A arrives first.

2. Evidence B arrives second.

3. Evidence C arrives third.

In a FIFO processing queue, the records are processed in the order **A** $\rightarrow$ **B** $\rightarrow$ **C**.

* **Connection to Algorithms:** Breadth-First Search (BFS) uses a queue to explore nodes level by level.

![queue diagram illustration](../assets/Drawn/Data%20Structure/06.png)

### Primary Operations

* **Enqueue:** Adds an item to the rear of the queue — $O(1)$.

* **Dequeue:** Removes an item from the front of the queue — $O(1)$.

* **Front:** Inspects the front item without removing it — $O(1)$.

### Real-World Applications

* CPU job scheduling and task queues.

* Printer spooling (documents printed in the order received).

* Web server request processing queues.

> **Check Yourself.** If A, B, and C enter a queue in that order, which item is removed first?
>
> **Answer:** A, because it entered the queue first.

# 4. Non-Linear Data Structures

## Overview of Non-Linear Data Structures

Unlike linear data structures, **non-linear structures** organize information through hierarchical or interconnected relationships:

* **Trees:** Organize nodes hierarchically through parent-child relationships.

* **Graphs:** Represent arbitrary connections between nodes, making them useful for modeling relationships and networks.

This module focuses on **graphs**, as they connect directly to Breadth-First Search (BFS) and Depth-First Search (DFS).

![Trees](../assets/Image_20261023165343_212_156.jpg)

![Trees](../assets/Image_20261023165341_211_156.jpg)

## Graphs

A **graph** is a non-linear network structure composed of a set of vertices (or nodes) $V$ and a set of edges $E$ that connect pairs of vertices, often written $G = (V, E)$.

![graph illustration](../assets/Drawn/Data%20Structure/07.png)

### Core Classifications

1. **Directed Graph (Digraph):** Edges have directions (one-way connections).

2. **Undirected Graph:** Edges are bidirectional (two-way connections).

3. **Weighted Graph:** Edges carry numerical values representing cost, distance, or latency.

4. **Unweighted Graph:** All edges carry equal weight (or no weight).

### Graph Representations

* **Adjacency Matrix:** A 2D grid of size $\vert{}V\vert{} \times \vert{}V\vert{}$ storing `1`s and `0`s (or weights) indicating connected vertex pairs.

* **Adjacency List:** An array or map of lists where index $i$ stores all vertices adjacent to vertex $i$.

# 5. Hash Tables

## Concept of Hash Tables

A **hash table** (or hash map) is a data structure that stores information as **key-value pairs**.

A **key** is used to locate its associated value. A **hash function** converts the key into an integer index that determines where the pair is stored in an **underlying array**.

For example, in a fictional FBI investigation, a case ID serves as the key, while the corresponding case record is the value. Hash tables provide **expected** $O(1)$ **lookup** under suitable conditions, making them efficient for retrieving records from large collections.

> **Important:** Hash tables are designed for exact-key retrieval. They do not recognize similar fingerprints, faces, or images.

![hash table diagram](../assets/Drawn/Data%20Structure/08.png)

## Hash Functions and Their Importance

A useful hash function should satisfy three core properties:

1. **Deterministic:** The same key always produces the same hash index when the function and table size remain unchanged.

2. **Uniform Distribution:** Keys are spread evenly across available array slots to minimize collisions.

3. **Efficient Computation:** Computing the hash is fast—typically $O(1)$ for fixed-size keys.

## Collision Resolution Strategies

A **collision** occurs when two distinct keys hash to the exact same array index.

![Collisions](../assets/Image_20261023165408_213_156.jpg)

### Chaining (Open Hashing)

In **chaining**, each array slot holds a pointer to a linked list (or bucket) of entries. When multiple keys map to the same index, the new key-value pair is appended to the list at that index, and the system checks stored keys in that bucket during lookup.

```
Index 0: Null
Index 1: [ Key 101 | ValA ] ──> [ Key 106 | ValB ] ──> Null
Index 2: Null
Index 3: [ Key 103 | ValC ] ──> Null

```

### Time Complexity

* **Expected Lookup / Insertion / Deletion:** $O(1)$, assuming a good hash function and a low load factor (controlled collisions).

* **Worst-Case Lookup:** $O(n)$ in basic chaining if nearly all keys collide into a single bucket.

## FBI Example: Retrieving Case Records

Suppose a fictional FBI analyst retrieves records using unique case IDs stored in a small hash table with $5$ slots ($0$ through $4$), using the hash function:

$$
\text{Index} = \text{Case ID} \bmod 5
$$

### Worked Example

Suppose Case ID `101` is already stored at index $1$ ($101 \bmod 5 = 1$), and the analyst searches for Case ID `106`:

1. Calculate $106 \bmod 5 = 1$.

2. Go to index $1$ in the hash table.

3. Traverse the chain at index $1$ to match key `106` and retrieve its record.

> **Check Yourself.** If Case ID `111` is added to the same hash table, which index will it map to, and will a collision occur?
>
> **Answer:** $111 \bmod 5 = 1$, so it maps to index $1$. **Yes, a collision occurs** because Case IDs `101` and `106` already occupy index $1$.

> **Common Mistake:** A hash table does not measure similarity between two records—it retrieves data by exact key. Pattern recognition in images belongs to machine learning models such as **connectionist AI**.

# 6. Essential Algorithms

**Algorithms** are finite, step-by-step instructions for solving a problem. A **program** is the implementation of one or more algorithms in a programming language.

## Linear Search and Binary Search

Searching algorithms locate a target value within a collection of data.

### 1. Linear Search

**Linear search** checks elements sequentially one by one until the target is found or the list ends. It works on both sorted and unsorted lists.

#### FBI Example: Searching Unsorted Case Records

Imagine searching for Case ID `91` in the unsorted list `[42, 17, 65, 28, 91]`. Linear search inspects `42`, `17`, `65`, `28`, and finally `91`—requiring $5$ **comparisons**.

![linear search](../assets/Drawn/Data%20Structure/09.png)

#### Pseudocode

```
FOR each item in the list:
    IF item equals target:
        RETURN its position
RETURN "Not found"

```

* **Best-Case Time Complexity:** $O(1)$ (target is at index $0$).

* **Worst-Case Time Complexity:** $O(n)$ (target is last or not present).

* **Advantage:** Works on unsorted data with no preprocessing.

* **Limitation:** Slow on large datasets.

### 2. Binary Search

**Binary search** repeatedly divides the remaining search range in half. **Binary search requires sorted data.**

#### FBI Example: Searching Sorted Case Records

Suppose the case IDs are sorted: `[17, 28, 42, 65, 91]`, and we search for Case ID `91`:

| Step | Search Range Indices | Middle Value | Action | 
| ----- | ----- | ----- | ----- | 
| 1 | $0 \dots 4$ | `42` | `91 > 42`; search the right half | 
| 2 | $3 \dots 4$ | `65` | `91 > 65`; search the right half | 
| 3 | $4 \dots 4$ | `91` | Match found at index $4$ | 

Binary search requires only $3$ **comparisons**.

#### Pseudocode

```
left = 0
right = list length - 1
WHILE left <= right:
    middle = (left + right) // 2
    IF list[middle] == target:
        RETURN middle
    ELSE IF list[middle] < target:
        left = middle + 1
    ELSE:
        right = middle - 1
RETURN "Not found"

```

* **Best-Case Time Complexity:** $O(1)$ (middle element matches immediately).

* **Worst-Case Time Complexity:** $O(\log n)$ (search space halves each step).

* **Advantage:** Very fast on large, sorted arrays.

* **Limitation:** Data must already be sorted; sorting unsorted data first takes $O(n \log n)$ time.

### 3. Comparing Linear and Binary Search

| Feature | Linear Search | Binary Search | 
| ----- | ----- | ----- | 
| Requires sorted data? | No | Yes | 
| Search method | Checks elements one by one | Repeatedly halves the search range | 
| Worst-case complexity | $O(n)$ | $O(\log n)$ | 
| Best suited for | Small or unsorted lists | Large, sorted arrays | 

### Practice Exercise

Given the unsorted list of fictional case IDs `[42, 17, 65, 28, 91]`:

1. Using linear search, how many comparisons are needed to find Case ID `28`?

2. Sort the list in ascending order.

3. Using binary search on the sorted list, how many comparisons are needed to find Case ID `28`?

4. Explain why standard binary search cannot be applied directly to the original unsorted list.

#### Answer Key

1. $4$ **comparisons:** `42`, `17`, `65`, `28`.

2. **Sorted list:** `[17, 28, 42, 65, 91]`.

3. $3$ **comparisons:** `42` (middle), `17` (left middle), `28` (match).

4. Binary search relies on sorted order to safely discard half of the remaining search space after each comparison.

## Breadth-First Search (BFS) and Depth-First Search (DFS)

BFS and DFS are fundamental graph traversal algorithms.

### Example: Five-Node Contact Network

Consider an undirected graph with five nodes (`A`, `B`, `C`, `D`, `E`) and the following connections:

```
      A
     / \
    B   C
    |   |
    D   E

```

* `A` connects to `B` and `C`.

* `B` connects to `D`.

* `C` connects to `E`.

**Traversal Rule:** Start at `A`. Process available neighbors alphabetically. Mark each node as discovered when it enters the queue or stack so nodes are not revisited.

### 1. Breadth-First Search (BFS)

BFS explores nodes **level by level** using a **queue (FIFO)**.

#### BFS Worked Example

| Step | Node Processed | Queue After Processing | 
| ----- | ----- | ----- | 
| Start | — | `[A]` | 
| 1 | `A` | `[B, C]` | 
| 2 | `B` | `[C, D]` | 
| 3 | `C` | `[D, E]` | 
| 4 | `D` | `[E]` | 
| 5 | `E` | `[]` | 

**BFS Visit Order:** $\text{A} \rightarrow \text{B} \rightarrow \text{C} \rightarrow \text{D} \rightarrow \text{E}$

BFS visits all nodes directly connected to `A` before moving to nodes two edges away. In an unweighted graph, BFS finds a path with the fewest edges between two nodes.

### 2. Depth-First Search (DFS)

DFS explores one branch as **deeply as possible before backtracking**, using a **stack (LIFO)**. To visit neighbors in alphabetical order when popping from the top (right) of the stack, push neighbors in reverse alphabetical order.

#### DFS Worked Example

![DFS Worked Example](../assets/Image_20261023160713_203_156.jpg)

![dfs diagram](../assets/Drawn/Data%20Structure/10.png)

| Step | Node Processed | Stack After Processing (Top on Right) | 
| ----- | ----- | ----- | 
| Start | — | `[A]` | 
| 1 | `A` | `[C, B]` | 
| 2 | `B` | `[C, D]` | 
| 3 | `D` | `[C]` | 
| 4 | `C` | `[E]` | 
| 5 | `E` | `[]` | 

**DFS Visit Order:** $\text{A} \rightarrow \text{B} \rightarrow \text{D} \rightarrow \text{C} \rightarrow \text{E}$

DFS follows the path $\text{A} \rightarrow \text{B} \rightarrow \text{D}$ to its dead end before backtracking to explore $\text{C} \rightarrow \text{E}$.

### 3. BFS vs. DFS Comparison

| Feature | Breadth-First Search (BFS) | Depth-First Search (DFS) | 
| ----- | ----- | ----- | 
| Data structure | Queue | Stack (or recursion) | 
| Ordering rule | FIFO | LIFO | 
| Exploration pattern | Level by level | Deep along one branch before backtracking | 
| Visit order (5-node graph) | `A, B, C, D, E` | `A, B, D, C, E` | 
| Typical use case | Shortest (fewest-edge) path in unweighted graphs | Path exploration, cycle detection, backtracking | 

![bfs vs dfs diagram](../assets/Drawn/Data%20Structure/11.png)

> **Important:** Both algorithms must track visited/discovered nodes to avoid infinite loops on graphs containing cycles.

### Practice Exercise

Using the five-node contact graph above:

1. Which algorithm uses a queue?

2. Which algorithm visits `D` before `C`?

3. Starting from `A`, what is the BFS visit order?

4. Why does DFS visit `D` before `C`?

#### Answer Key

1. **BFS** uses a queue.

2. **DFS** visits `D` before `C`.

3. $\text{A} \rightarrow \text{B} \rightarrow \text{C} \rightarrow \text{D} \rightarrow \text{E}$.

4. DFS follows the $\text{A} \rightarrow \text{B} \rightarrow \text{D}$ branch completely before backtracking to explore `C`.