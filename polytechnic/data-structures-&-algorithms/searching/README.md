# 03 – Searching

## Overview

Searching is the process of finding an item within a sequence using a search key.

This topic introduces sequential search and binary search, comparing how each algorithm locates an item in a collection.

## Key Areas

### 1. Sequential Search

Sequential search, also known as linear search, compares each item in a list against the target search key.

The search terminates when:
- A matching item is found.
- The list has been exhausted without finding a match.

The lecture discusses best- and worst-case comparisons for a successful search.

### 2. Searching Unsorted Lists

For an unsorted list, sequential search examines items one at a time.

The number of comparisons depends on the position of the target item or whether it is present.

### 3. Searching Sorted Lists

Sequential search can also be applied to sorted lists.

The ordering of the data may allow the search to terminate early when the target cannot be found further along the list.

### 4. Binary Search

Binary search is introduced as a search algorithm for sorted collections.

It repeatedly narrows the search range by examining the middle item and determining which half may contain the target.

The lecture compares binary search with sequential search.