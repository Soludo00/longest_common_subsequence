# Longest Common Subsequence (Dynamic Programming)

## Overview

In this project I implemented the Longest Common Subsequence (LCS) problem using dynamic programming.

The goal of the problem is to find the longest sequence of characters that appears in the same order in two different strings. The characters do not have to be next to each other, but they must appear in the same order.

This problem is commonly used to demonstrate how dynamic programming can be used to solve problems that have overlapping subproblems.


## How the Algorithm Works

The algorithm builds a table that stores the length of the longest common subsequence for different parts of the two strings.

The main idea is:

1. Compare characters from the two strings.
2. If the characters match, add 1 to the result from the previous diagonal value.
3. If the characters do not match, take the maximum value from either the left or top cell.
4. Continue filling the table until the entire table is completed.

The value in the bottom-right corner of the table gives the length of the longest common subsequence.


## Time Complexity

The time complexity of the dynamic programming solution is O(m × n).

Where:

- m is the length of the first string
- n is the length of the second string

The algorithm fills a table of size (m + 1) × (n + 1).


## Implementation

The algorithm is implemented in C++.

Source file:

src/lcs.cpp

The program compares two example strings and prints the length of their longest common subsequence.


## What I Learned

While working on this problem I learned more about:

- how dynamic programming solves problems with overlapping subproblems
- how tables are used to store intermediate results
- how the LCS problem appears in applications like text comparison and DNA sequence analysis

# Program Output

Below is a screenshot of the program running in VS Code.

![Merge Sort](MergeSort.png)
