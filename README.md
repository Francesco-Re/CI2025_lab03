# CI2025_lab03
## Problem Definition
Find the shortest path between two cities. Given a set of cities, determine (if it exists and is positive) the shortest path connecting a specified starting city to a destination city.

## Solution Definition
The solution is a list of integers representing the sequence of cities to travel from the starting city to the ending city. A path is considered valid only if it reaches the destination city. A Depth-First Search (DFS) approach is used to explore possible paths. To avoid cycles, each city is visited at most once per path. Valid solutions have a length of at least two (if the start and end cities are neighbors) and at most n cities.