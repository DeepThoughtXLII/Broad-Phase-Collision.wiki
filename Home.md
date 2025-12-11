# Broad Phase Collision (BPC)
Collision detection in games or simulations is usually divided into two main phases: the broad phase and the narrow phase.

Broad-phase collision detection determines which objects might collide. It reduces the number of checks by filtering out pairs that are far apart.
Narrow-phase collision detection determines whether two objects are actually colliding.

The most basic of broad phase collision is the complete lack of one, in that it assumes all objects can collide with each other without doing any sort of sorting or grouping of any kind. It linearly checks every object with every other object. 
After linear collision checking, there are many more strategies of reducing the number of collision pairs checked each frame.
This project aims to compare different Broad Phase Collision Strategies in 2D space and their performance in the context of different simulations.

# Spatial Partitioning
Spatial Partitioning is one very popular way to separate which collision pairs are most likely to collide in a frame. As the name implies, the algorithm separates the space in which the objects-to-be-checked are moving into sections (partitions) and uses them to group collision pairs close to each other. This project will focus on two specific way to partition space. The uniform grid and the Quad tree. 

## Uniform Grid

![screenshot of unity scene space displaying gizmos of a grid separating circles into spaces and showing object counts per grid space](https://github.com/DeepThoughtXLII/Broad-Phase-Collision/blob/main/wiki_images/Screenshot%202025-12-07%20225734.png)

Using a uniform grid, to divide the game space into even squares, ensures simple updating of the grid and the positions of objects inside the grid.
In this implementation of the uniform grid, we assume a grid over the entire coordinate space and calculate the object position with regard to the grid coordinates in order to determine which objects are contained in the same vicinity. A dictionary keeps track of occupied cell coordinates and related object lists of cell occupants. This represents the grid and makes the look-ups fast. 


## Quadtree

![screenshot of unity scene space displaying gizmos of a grid separating circles into spaces and showing object counts per grid space](https://github.com/DeepThoughtXLII/Broad-Phase-Collision/blob/main/wiki_images/Screenshot%202025-12-07%20225818.png)

A quad tree recursively separates the collision space into grids of four spaces, when necessary. Essentially, it checks each space for its size and/or the number of objects occupying it. If a cell is occupied by too many objects and has not reached a minimum size yet, it gets split in four again. Then we check those new cells again and those again. This results in a tree structure of quads (because each cell is divided into 4) which is where the name comes from. This strategy is good, because it separates only the space that needs it and accounts especially for situations, when objects are grouped close together as the partitioning scales with the distribution of objects.

# Program Structure
This implementation of different BPC strategies was developed with C# in Unity, but exists completely separate of the Unity collision system.

# Quadtrees vs Uniform Grid
With the Implementation of the uniform grid to only compute occupied cells and the quad tree being uniquely suited to partition space and prioritizing grouped areas. It is interesting to evaluate the difference in performance and efficiency in minimizing collision checks.

## frametime(s) / frames for objects 100/200/400/800
For this first analysis, I am comparing the performance of the quad tree and uniform grid by recording the frame time in seconds per frame.
The observed simulation spawns circles contained evenly in a space. Each circle shares the same speed, but moves into a random direction.
After each frame, the amount of frame time passed gets saved. This results in shorter graphs for lower average fps.
When 30 seconds have passed in real time the simulation stops on its own. The graph labelled "linear" shows linear collision detection (in that each object is checked against all other objects (linearly)). It represents the control to the other two graphs.

_chart 1 - collision simulation of 100 circles_
![collSim100.png](https://github.com/DeepThoughtXLII/Broad-Phase-Collision/blob/main/wiki_images/collSim100.png)

_chart 2 - collision simulation of 200 circles_
![collSim200.png](https://github.com/DeepThoughtXLII/Broad-Phase-Collision/blob/main/wiki_images/collSim200.png)

_chart 3 - collision simulation of 400 circles_
![collSim200.png](https://github.com/DeepThoughtXLII/Broad-Phase-Collision/blob/main/wiki_images/collSim400.png)

_chart 4 - collision simulation of 800 circles_
![collSim200.png](https://github.com/DeepThoughtXLII/Broad-Phase-Collision/blob/main/wiki_images/collSim800.png)

_chart 5 - average frames per second comparing different obj counts_
![avgFPS.png](https://github.com/DeepThoughtXLII/Broad-Phase-Collision/blob/main/wiki_images/avgFPS.png)

## Evaluation
It can easily be observed that both BPC strategies are a clear improvement over the linear/no broad phase collision strategy. As more objects are part of the simulation, the gap between the control and the quadtree/uniform grid partitioning gets bigger. Collision detection with BPC scales much better than linear collision checking.

The uniform grid partitioning strategy also performs better than the quadtree. This is could be due to the computation of the quadtree every frame as opposed to the uniform grid, which merely gets updated. A big advantage the quadtree would usually have over the uniform grid is its advantage in only partitioning more space in areas where this is needed and dynamically scaling cell sizes. The simulation of balls was evenly distributed in this test.
In the final comparison of the average fps over each different system, it can be observed that the gap between each strategy and especially the uniform grid and quadtree, decreases as object amounts scale. This is likely due to the grid getting updated taking longer as more grid cells are needed to divide the larger space and accommodate the objects. Since the simulation tries to largely maintain the density of objects in space as it scales up.

Looking at the average fps (chart 5), the performance of the quad tree and uniform grid aren't marginally better at large circle amounts. This could be due to the amount of objects requiring updating in the spatial structures (grid/tree). The updating of circle positions and partitioning in groups is O(n). 

## collision checks / frames for objects 100/200/400/800
Another metric to evaluate and compare both strategies beside fps is the amount of collision checks performed. This metric helps determine which strategy is the most efficient in its role as Broad Phase Collision Detection, but does fail to take into account other aspects of each strategy that might affect performance. This is why it is important not to look at in context of other metrics (like fps)). 

_chart 6 - collision checks for 100 circles_
![collSim200.png](https://github.com/DeepThoughtXLII/Broad-Phase-Collision/blob/main/wiki_images/collCheck100.png)

_chart 7 - collision checks for 200 circles_
![collSim200.png](https://github.com/DeepThoughtXLII/Broad-Phase-Collision/blob/main/wiki_images/collCheck200.png)

_chart 8 - collision checks for 400 circles_
![collSim200.png](https://github.com/DeepThoughtXLII/Broad-Phase-Collision/blob/main/wiki_images/collCheck400.png)

_chart 9 - collision checks for 800 circles_
![collSim200.png](https://github.com/DeepThoughtXLII/Broad-Phase-Collision/blob/main/wiki_images/collCheck800.png)

_chart 10 - standard deviation of collision checks_
![collSim200.png](https://github.com/DeepThoughtXLII/Broad-Phase-Collision/blob/main/wiki_images/standardDev.png)

## Evaluation
In this analysis, the linear control graph has been removed. Statistics including it can be observed at [this link](https://github.com/DeepThoughtXLII/Broad-Phase-Collision/tree/main/wiki_images) under the names collisonChecksXXXAll. It has been removed, because the high difference in numbers between linear checks makes it difficult to observe the other two graphs. Collision checks of the quad tree and uniform grid are much lower than for the linear control, however. This reinforces the assumption that the scaling of the uniform grid and quadtree in the previous analysis at high object counts is due to the clearing & updating of their respective structures. Further, in chart 10, which visualizes the standard deviation for each algorithm (the average deviation from the average collision count) it's possible to make another interesting observation. The uniform grid has a higher standard deviation than the quadtree, the control has no standard deviation as its collision checks are constant. A high standard deviation in this instance means, that the strategy is adaptable to more or less collision checks based on the density of objects in different spaces.

# Conclusion
In conclusion it is obvious, that having broad phase collision detection is a clear improvement over having none and at least in this implementation, the uniform grid does perform and scale better than the quad tree. 

Finally, it would be fascinating to dive deeper into the bottlenecks of updating the quad tree and uniform grid in order to improve their performance at high object counts. Further, it could also be interesting to explore some other metrics like memory usage.  

# Sources
[Quadtree Explanation, MrHeyheyhey27](https://www.youtube.com/watch?v=jxbDYxm-pXg)

[Real-time Collision Detection, Chris Ericson](http://www.r-5.org/files/books/computers/algo-list/realtime-3d/Christer_Ericson-Real-Time_Collision_Detection-EN.pdf)

[Broadmark: A Testing Framework for Broad-Phase Collision
Detection Algorithms, Ygor Rebouças Serpa, Maria Andréia Formico Rodrigues](https://diglib.eg.org/server/api/core/bitstreams/d1ac9824-285d-4dfa-8184-17e165bdacfd/content)

[Quadtrees - Blazingly Fast Collision, Rust without rust](https://www.youtube.com/watch?v=vfs6qRP2bSU)