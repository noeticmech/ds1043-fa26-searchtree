# Solution Shapes

- **Constant** if we can solve the problem looking at a single datapoint
- **Logarithmic** if we can solve the problem by cutting it in half repeatedly
- **Linear** if we can solve the problem by looking at each datapoint
- **linearithmic** if we divide logarithmically and "conquer" linearly
- **Quadratic** if we solve the problem by comparing each datapoint to every other datapoint
- **Exponential** if we're looking for an optimal combination

# Guiding Principles

- Worst-Case Analysis
  - More useful than Best-Case
  - Easier to think about than Average-Case (too many unknowns)
- "Big Picture" Analysis
  - ignore implementation and hardware differences
  - by ignoring constant factors 2n + 1 => n
- Asymptotic Analysis
  - Performance matters more with larger values of n
  - Some measure of rate of growth in time for values of n

# Rate of Growth

Big-Oh notation (informal) is used to communicate rate of growth.
- **Constant** O(1)
- **Logarithmic** O(log n)
- **Linear** O(n)
- **Linearithmic** O(n log n)
- **Quadratic** O(n^2)
- **Exponential** O(c^n) O(n^n) O(n!)

# Examples
- Bubblesort O(n^2)
- Mergesort O(n log n)
- Insertionsort O(n^2) (Python's sort is a combination of Insertion and Merge)
- Most of our list operation are going to be O(n)
  - Appending to / Popping from the end O(1)
  - len() is O(1)
- Most of our dict operation are going to be O(1)
  - update() or clear() are O(n)
- Loops
  - Simple loop O(n)
  - if loop body is O(n^k), loop will be O(n^k+1)
- Sorts are O(n log n) 