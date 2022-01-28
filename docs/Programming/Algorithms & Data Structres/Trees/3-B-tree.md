# B-tree
The goal of a B-tree is to not have to load an entire tree into memory. Only a bit by bit can be loaded in for processing. The order of a B-tree means something slightly different then with a normal tree.

If a B-tree has the order of $n$ then it has the following properties:
1. Each node has a maximum of $2n$ elements.
2. Each node, expect for the root, has at least n elements.
3. Each node, that is not a leaf, has $m+1$ successors, where $m$ is the number of elements the node has.
4. All leaf nodes are on the same level.
5. All nodes have $m$ keys + reference to its data that are sorted in ascending orders of there keys and $m+1$ references to its successors.

Below we can see a B-tree with the order of 2.

![bTreeOrder2](bTreeOrder2.png)

## Operations
### Search
To find a key we start of in a node and look at its elements. We then increase our counter i until one of the elements either is the key or is larger then the key. If the element is the key we get the corresponding data. If not and the node is a leaf we could not find the key. Otherwise we continue recursively by getting the node that is on the right side of the element.
```java
E find(Node<K> node, K key) {
	int i = 0;
	while (i < node.m && key.compareTo(node.keys[i]) > 0) {
		i++;
	}
	if (i < node.m && key.equals(node.keys[i])) {
		return dataBlock(node.data[i]);
	}
	if (node.isLeaf()) {
		return null;
	}
	Node<K> child = diskRead(node.successor[i]);
	return find(child, key);
}
```

### Insert
When inserting we always want to insert in a leaf node. Here 3 scenarios can happen. 
#### Case 1 
The leaf isn't full and we can just simply add it.
![bTreeInsertCase1](bTreeInsertCase1.png)

#### Case 2a
The leaf is full so we have to split up the leaf. We split the leaf by taking the middle element and put it into the parent and create a new node with the elements that were to the right of the middle element.
![bTreeInsertCase2a1](bTreeInsertCase2a1.png)
![bTreeInsertCase2a2](bTreeInsertCase2a2.png)

#### Case 2b
It can happen that when splitting the node and putting the middle element in the parent the parent is already full so the you have to perform another split. This process can repeat all the way to the root until a new root is created.
![bTreeInsertCase2b](bTreeInsertCase2b.png)

### Remove

## Time Complexities