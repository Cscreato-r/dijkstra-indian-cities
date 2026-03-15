
# Dijkstra’s Algorithm for Indian Cities

This project implements **Dijkstra’s Algorithm (Uniform Cost Search)** in C to compute the shortest distance between cities in India using road distances.

Cities are represented as **nodes in a graph** and the road distances between them are represented as **weighted edges**. The program calculates the shortest distance from a selected source city to all other cities.

The cities used in this implementation are **Hyderabad, Bangalore, Chennai, Mumbai, and Delhi**. Approximate road distances between these cities were taken from publicly available sources and used to construct the graph.

The algorithm works by initializing the source city with distance zero and all other cities with infinity. It repeatedly selects the unvisited city with the smallest distance and updates the distances of its neighboring cities until all cities have been processed.

The program is written in **C** and uses an **adjacency matrix representation of the graph**.

To compile the program:

```
gcc dijkstra.c
```

To run the program:

```
./a.out
```

The output displays the **shortest distance from the source city to all other cities**.

If you want, I can also give you a **better repository structure (2 files only)** so it looks **clean when you submit the GitHub link**.
