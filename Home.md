# Broad Phase Collision Detection
Collision detection in games or simulations is usually divided into two main phases: the broad phase and the narrow phase.

Broad-phase collision detection determines which objects might collide. It reduces the number of checks by filtering out pairs that are far apart.
Narrow-phase collision detection determines whether two objects are actually colliding.

The most basic of broad phase collision is the complete lack of one, in that it assumes all objects can collide with each other without doing any sort of sorting or grouping of any kind. It linearly checks every object with every other object. 
After linear collision checking, there are many more strategies of reducing the number of collision pairs checked each frame.
This project aims to compare different Broad Phase Collision Strategies in 2D space and their performance in the context of different simulations.

# Spatial Partitioning
Spatial Partitioning is one very popular way to separate which collision pairs are most likely to collide in a frame. As the name implies, the algorithm separates the space in which the objects-to-be-checked are moving into sections (partitions) and uses them to group collision pairs close to each other. This project will focus on two specific way to partition space. The uniform grid and the Quad tree. 

## Uniform Grid
![scrrenshot of unity scene space displaying gizmos of a grid separating circles into spaces and showing object counts per grid space](https://github.com/DeepThoughtXLII/Broad-Phase-Collision/blob/main/wiki_images/Screenshot%202025-12-06%20132958.png)

## Quadtree

# Program Structure

# Testing
![diagram300](https://github.com/DeepThoughtXLII/Broad-Phase-Collision/blob/main/wiki_images/diagram300.png)

![diagram500](https://github.com/DeepThoughtXLII/Broad-Phase-Collision/blob/main/wiki_images/diagram500.png)

![diagram1000](https://github.com/DeepThoughtXLII/Broad-Phase-Collision/blob/main/wiki_images/diagram1000.png)
## Evaluation

# Sources
[Quadtree Explanation, MrHeyheyhey27](https://www.youtube.com/watch?v=jxbDYxm-pXg)

[Real-time Collision Detection, Chris Ericson](http://www.r-5.org/files/books/computers/algo-list/realtime-3d/Christer_Ericson-Real-Time_Collision_Detection-EN.pdf)

[Broadmark: A Testing Framework for Broad-Phase Collision
Detection Algorithms, Ygor Rebouças Serpa, Maria Andréia Formico Rodrigues](https://diglib.eg.org/server/api/core/bitstreams/d1ac9824-285d-4dfa-8184-17e165bdacfd/content)

[Quadtrees - Blazingly Fast Collision, Rust without rust](https://www.youtube.com/watch?v=vfs6qRP2bSU)