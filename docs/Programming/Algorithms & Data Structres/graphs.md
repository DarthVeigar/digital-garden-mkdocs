# Graphs
## Storing graphs
### Adjacency matrix
When storing a graph in an adjacency matrix we have a matrix that is $n \times n$, with $n$ being the number of vertices in the graph. 

So for a weighted graph we use `int[][] G = new int[n][n]` where the value stored at `G[x][y]` corresponds to the weight from vertex $x$ (row) to vertex $y$ (col). If there is no edge between 2 vertices then there are a few ways of storing this. Either we set the value as 0 or `Integer.MAX_VALUE` or we use an Integer array and set it to null.

If the graph is unweighted we can either use the same 2D int array and just store all edge weights as 1 or we can use a 2D boolean array which interestingly does use less space in java. A normal boolean variable uses 32 bits in java just like an int however in an array each boolean value only takes up 8 bits.

If the graph is undirected then $G = G^T$ so if there is an edge between the vertices $x$ and $y$ the value needs to be set at `[x][y] and [y][x]`.

The biggest problem with storing graphs this way is that $O(n^2)$ memory is needed and we waste a lot of space as in most cases there are only a few edges and we don't need to be able to store every possible combination.

![adjacencyMatrix](adjacencyMatrix.png)

```java
public class UndirectedUnweightedGraph {
	private final boolean[][] adjMatrix;
	public final int n;
	public GraphI(int numNodes) {
		if (numNodes < 1) throw new IllegalArgumentException();
		this.adjMatrix = new boolean[numNodes][numNodes];
		this.n = numNodes;
	}
	public boolean addEdge(int u, int v){
		if(0<= u && u<n && 0 <= v && v<n){
			if(adjMatrix[u][v]) return false;
			adjMatrix[u][v] = adjMatrix[v][u] = true;
			return true;
		}
		throw new IndexOutOfBoundsException();
	} 
}
```

### Edge table
An other easy but less common alternative to the adjacency matrix is a list or table of edges. With edges having the following structure
```java
class Edge {
	int from, to, weight;
}
```
If it is an unweighted graph the weight can just be omitted and if it is an undirected graph you can either have two entries for each edge or handle from and to the same way.

The nice things about this solution is that it only uses memory of $O(m)\,, m= \text{Number of edges}$
### Adjacency list
In an adjacency list we store all edges that are connected to a certain vertex. We then have a list of adjacency lists for the entire graph. And adjacency list can be just a simple array but is also often seen as a linked list due to being dynamic. If the graph is undirected an edge appears in both adjacency lists. This structure only uses $O(n+m)$ memory with $n$ being the amount of vertices and $m$ the amount of edges.

## Graph traversal
### Depth first search (DFS)
### Breadth first search (BFS)

## Connected components
## Spanning tree

## Topological sort
The goal of a topological sort is given a list of items with dependencies, (ie. item 5 must be completed before item 3, etc.) to produce an ordering of the items that satisfies the given constraints. In order for the problem to be solvable, there can not be a cyclic set of constraints. (We can't have that item 5 must be completed before item 3, item 3 must be completed before item 7, and item 7 must be completed before item 5, since that would be an impossible set of constraints to satisfy.) Meaning we can model this problem with a directed unweighted acyclic graph. When all the vertices are topologically ordered in a row all the edges go from left to right.

### Kahn's algorithm
Kahn's algorithm describes a way in which we can find a topological order. 
```c
L ← Empty list that will contain the sorted elements
S ← Set of all nodes with no incoming edge so indeg(v)=0

while S is not empty do
    remove a node n from S
    add n to L
    for each node m with an edge e from n to m do
        remove edge e from the graph
        if m has no other incoming edges then
            insert m into S
	!!!!!OR!!!!!
	for each node m with an edge e from n to m do
        reduce indeg(m) by one
        if indeg(m)==0
            insert m into S

if graph still has edges then
    return error (graph has at least one cycle)
else 
    return L (a topologically sorted order)
```
Depending on the order that the nodes n are removed from set S, a different solution is created. A possible solution could with an Adjacent matrix could look something like this.

```java
private final boolean[][] adjMatrix;
public final int n;

public int[] topsort(){
	int[] indeg = new int[n]; // calculate indegree
	for (int i=0; i<n;i++){
		for (int j=0; j<n; j++){
			indeg[i] += adjMatrix[j][i] ? 1:0;
		} 
	}
	Queue S = new LinkedList(); // topsort init queue
	for (int i=0; i<n; i++){
		if(indeg[i]==0) S.add(i);
	}
	int[] result = new int[n]; // topsort step
	for(int i=0; i<n; i++){
		if(!S.isEmpty()){
			result[i] = (int) S.remove();
			for(int j=0; j<n; j++){
				if(adjMatrix[result[i]][j]) {
					indeg[j]--;
					if(indeg[j] == 0) S.add(j);
				} 
			} 
		}
		return null;
	}
	return result;
}
```

#### Time complexity
If we have $n$ vertices with $m$ edges and have stored that graph in an Adjacency list then to calculate all vertices indeg takes O(n+m), adding all vertices with indeg 0 to S takes O(n). Each edge is followed once to reduce hte indeg of a vertex O(m), each node is added and removed once from S O(n) which leads to O(m+n)
## Shortest path
### For unweighted graphs
### For weighted graphs

