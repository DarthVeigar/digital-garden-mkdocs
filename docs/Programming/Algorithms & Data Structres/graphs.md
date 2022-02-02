# Graphs
## Storing graphs
### Adjacency matrix
When storing a graph in an adjacency matrix we have a matrix that is $n \times n$, with $n$ being the number of vertices in the graph. 

So for a weighted graph we use `int[][] G = new int[n][n]` where the value stored at `G[x][y]` corresponds to the weight from vertex $x$ to vertex $y$. If there is no edge between 2 vertices then there are a few ways of storing this. Either we set the value as 0 or `Integer.MAX_VALUE` or we use an Integer array and set it to null.

If the graph is unweighted we can either use the same 2D int array and just store all edge weights as 1 or we can use a 2D boolean array which interestingly does use less space in java. A normal boolean variable uses 32 bits in java just like an int however in an array each boolean value only takes up 8 bits.

If the graph is undirected then $G = G^T$ so if there is an edge between the vertices $x$ and $y$ the value needs to be set at `[x][y] and [y][x]`.

### Edge table
### Adjacency list

## Graph traversal
### Depth first search (DFS)
### Breadth first search (BFS)

## Connected components
## Spanning tree

## Topological sort

## Shortest path
### For unweighted graphs
### For weighted graphs

