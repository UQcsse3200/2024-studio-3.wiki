This wiki will outline the design decisions involved with the grid layout and bench upgrades. 

- [1. SECTION1](https://github.com/UQcsse3200/2024-studio-3/wiki/Bench-Upgrade/#SECTION1)
- [2. SECTION2](https://github.com/UQcsse3200/2024-studio-3/wiki/Bench-Upgrade/#SECTION2)


# Grid creation
## Bench tile design
![bench_test](https://github.com/user-attachments/assets/363b8ef5-c3ba-4f27-b25e-2b56d179abb7)


The initial plan was to create a grid in order to place the benches. The idea was to create something similar to the tiles being created in the `TerrainFactory`. So we tried creating a new type of tile called Bench and implementing it by adding into the layer being created the same way I created the `Customer Tiles` when we implemented the blue area for customers. A function was added called create_bench_grid. However, after spending a few hours doing this, we realised the inefficiency of the idea. It would created issues when having to deal with collisions and we also realised that the benches should not be created the same way floor tiles are. This is because Benches are objects/obstacles and hence should not be part of the terrain. It would be more suitable to create them on top of that terrain being created. The initial commits on the team7-bench branch are attempts of this implementation.

# Modifying ForestGameArea
We decided to switch into adding the bench tiles into ForestGameArea. We 