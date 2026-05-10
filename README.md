# Assignment 4 - Graph Traversal and Representation System

## Project Overview

This project implements graph traversal algorithms using Java.

The graph is represented using an adjacency list.

Algorithms implemented:
- Breadth-First Search (BFS)
- Depth-First Search (DFS)

---

# Classes

## Vertex
Represents a graph vertex.

## Edge
Represents a connection between two vertices.

## Graph
Stores graph structure using adjacency list and contains BFS and DFS algorithms.

## Experiment
Runs traversal experiments and measures execution time.

---

# BFS

Breadth-First Search explores vertices level by level.

Time Complexity:
O(V + E)

Use Cases:
- Shortest path
- Social networks
- Web crawling

---

# DFS

Depth-First Search explores deeply before backtracking.

Time Complexity:
O(V + E)

Use Cases:
- Path finding
- Cycle detection
- Topological sorting

---

# Experimental Results

| Graph Size | BFS Time | DFS Time |
|------------|----------|----------|
| 10         | Fast     | Fast     |
| 30         | Medium   | Medium   |
| 100        | Slower   | Slower   |

---

# Reflection

This assignment helped me understand graph traversal algorithms and adjacency list representation.

BFS explores graphs level by level while DFS explores deeply first.

I learned how graph size affects traversal performance and how to measure execution time using nanoTime().
