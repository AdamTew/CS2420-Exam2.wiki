# Sorting <a name="sorting"></a> [Instructor Notes](https://usu.instructure.com/courses/388377/files/58888554/download?wrap=1)
  
|Main Idea|Sub Idea|Complexity|Adaptive|Stable|in-Place|
|---|---|---|---|---|---|
|Sort Theory	| Adaptive(Non-oblivious)	| Definition |
|				|Stable						| Definition |
|Non-Recursive Sorts|Bubble Sort|		O(n^2)|Adaptive|Stable
|						|Insertion Sort|	O(n^2)|Adaptive|Stable
|						|Selection Sort|	O(n^2)|Not Adaptive|Not Stable
|Recursive Sorts	|Quicksort|
|					|Shell|
|					|Heap|
|					|Merge|


## Adaptive / Non-Oblivious

- faster with mostly sorted data

## Stable

## In-Place

## Non-Recursive Sorts <a name="sorting-non-recursive-sorts"></a>

|Sorts|Complexities|Oblivious|Adaptive|Stable
|---|---|---|---|---|
|Bubble|O(n) - O(n^2)||Adaptive|Stable
|Selection|O(n^2)||Not Adaptive|not stable
|Insertion|O(n) - O(n^2)||Adaptive|Stable

## bubble sort

- A sorting algorithm is said to be stable if two objects with equal keys appear in the same order in sorted output as they appear in the input array to be sorted. Some sorting algorithms are stable by nature like Insertion sort, Merge Sort, Bubble Sort, etc.Oct 5, 2009

## Insertion Sort
> Although it is one of the elementary sorting algorithms with O(n2) worst-case time, insertion sort is the algorithm of choice either when the data is nearly sorted (because it is adaptive) or when the problem size is small (because it has low overhead).

>For these reasons, and because it is also stable, insertion sort is often used as the recursive base case (when the problem size is small) for higher overhead divide-and-conquer sorting algorithms, such as merge sort or quick sort. 


## Selection Sort

> From the comparions presented here, one might conclude that selection sort should never be used. It does not adapt to the data in any way (notice that the four animations above run in lock step), so its runtime is always quadratic.

> However, selection sort has the property of minimizing the number of swaps. In applications where the cost of swapping items is high, selection sort very well may be the algorithm of choice. 

## Recursive Sorts  
|Sorts|Complexities|Adaptive|Stable|in-place|
|---|---|---|---|---|
|Quicksort|
|Shell|O(n^1/2) - O(nlogn)|Adaptive|not stable
|Heap|Ologn)|Not adaptive|Not stable|in-place
|Merge|O(nlogn)|Not adaptive|Stable

## Quicksort

- partitions


## Shell Sort
> The worse-case time complexity of shell sort depends on the increment sequence. For the increments 1 4 13 40 121..., which is what is used here, the time complexity is O(n3/2). For other increments, time complexity is known to be O(n4/3) and even O(n·lg2(n)). Neither tight upper bounds on time complexity nor the best increment sequence are known.

> Because shell sort is based on insertion sort, shell sort inherits insertion sort's adaptive properties. The adapation is not as dramatic because shell sort requires one pass through the data for each increment, but it is significant. For the increment sequence shown above, there are log3(n) increments, so the time complexity for nearly sorted data is O(n·log3(n)).

> Because of its low overhead, relatively simple implementation, adaptive properties, and sub-quadratic time complexity, shell sort may be a viable alternative to the O(n·lg(n)) sorting algorithms for some applications when the data to be sorted is not very large. 

## Heap Sort
> Heap sort is simple to implement, performs an O(n·lg(n)) in-place sort, but is not stable.

> The first loop, the Θ(n) "heapify" phase, puts the array into heap order. The second loop, the O(n·lg(n)) "sortdown" phase, repeatedly extracts the maximum and restores heap order.

> The sink function is written recursively for clarity. Thus, as shown, the code requires Θ(lg(n)) space for the recursive call stack. However, the tail recursion in sink() is easily converted to iteration, which yields the O(1) space bound.

> Both phases are slightly adaptive, though not in any particularly useful manner. In the nearly sorted case, the heapify phase destroys the original order. In the reversed case, the heapify phase is as fast as possible since the array starts in heap order, but then the sortdown phase is typical. In the few unique keys case, there is some speedup but not as much as in shell sort or 3-way quicksort. 


## Mege Sort
> Merge sort is very predictable. It makes between 0.5*lg(n) and lg(n) comparisons per element, and between lg(n) and 1.5*lg(n) swaps per element. The minima are achieved for already sorted data; the maxima are achieved, on average, for random data. If using Θ(n) extra space is of no concern, then merge sort is an excellent choice: It is simple to implement, and it is the only stable O(n·lg(n)) sorting algorithm. Note that when sorting linked lists, merge sort requires only Θ(lg(n)) extra space (for recursion).

> Merge sort is the algorithm of choice for a variety of situations: when stability is required, when sorting linked lists, and when random access is much more expensive than sequential access (for example, external sorting on tape).

> There do exist linear time in-place merge algorithms for the last step of the algorithm, but they are both expensive and complex. The complexity is justified for applications such as external sorting when Θ(n) extra space is not available. 

