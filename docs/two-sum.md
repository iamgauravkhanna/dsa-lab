# Two Sum

## Problem

Given an array of integers `nums` and an integer `target`, return the indices of the
two numbers such that they add up to `target`.

Assume that:

- exactly one valid answer exists
- you may not use the same element twice
- the answer can be returned in any order

## Solution 1: Brute Force

The simplest way to solve the problem is to check every possible pair.

### Idea

- Pick the first number
- Compare it with every number after it
- If the pair adds up to `target`, return both indices

### Why it works

This checks every possible combination, so it will always find the correct pair
when one exists.

### Complexity

- Time: `O(n^2)`
- Space: `O(1)`

### Code

Reference: [`src/main/java/com/dsa_lab/TwoSum.java`](/Users/gaurav.khanna/code/personal/dsa-lab/src/main/java/com/dsa_lab/TwoSum.java)

## Solution 2: Hash Map

This version improves performance by storing previously seen numbers in a map.

### Idea

- For each number, compute the value needed to reach `target`
- Check whether that value has already been seen
- If yes, return the stored index and the current index
- If not, store the current number and index in the map

### Why it works

Instead of scanning the array repeatedly, the hash map lets you look up the needed
value in constant time on average.

### Complexity

- Time: `O(n)`
- Space: `O(n)`

### Code

Reference: [`src/main/java/com/dsa_lab/TwoSum_2.java`](/Users/gaurav.khanna/code/personal/dsa-lab/src/main/java/com/dsa_lab/TwoSum_2.java)

## Notes

This repository will keep growing with more DSA solutions, explanations, and
complexity notes.

