## Binary Tree
A binary tree is a tree with the order of 2. Meaning that a node is either a leaf or has left and/or right child.

![binaryTree](binaryTree.png)

By adding empty leaves we can make sure the binary tree is always filled which can make certain operations and algorithms easier. We add the empty leaves by first adding 2 empty leaves to all leaves which make the leaves to inner nodes. Then all inner nodes that only have one child receive an empty leaf.

![alternativeBinaryTree](alternativeBinaryTree.png)

## Traversal orders
There are multiple ways to traverse a tree each one giving a different result.

### Pre-order, NLR
In this order a node visited before its left and right subtree is traversed.
1.  Visit the current node.
2.  Recursively traverse the current node's left subtree.
3.  Recursively traverse the current node's right subtree.

![preOrderTree](preOrderTree.png)

### Post-order, LRN
In this order a node is visited after its left and right subtree has been traversed.
1.  Recursively traverse the current node's left subtree.
2.  Recursively traverse the current node's right subtree.
3.  Visit the current node.

![postOrderTree](postOrderTree.png)

### In-order, LNR
In this order a node is visited in between the traversal of its left and right subtree.
1.  Recursively traverse the current node's left subtree.
2.  Visit the current node.
3.  Recursively traverse the current node's right subtree.

![inOrderTree](inOrderTree.png)

## Binary search tree
A binary search tree is a binary tree where each node has a key. *key(v)=Key of the node v*. The important thing here is that in the left subtree of a node there are only nodes with keys that are smaller then the key of the node. In the right subtree accordingly only nodes with a key that are the same or larger.

Interestingly when traversing the tree in-order we can see that the keys ascend. 

![inOrderBinarySearchTree](inOrderBinarySearchTree.png)

### Operations

#### Insert
When inserting a node you need to find the ideal place for insertion. This is started by comparing it with the root and seeing whether it belongs in the left or right half. This is then repeated recursively repeated until the insertion point is found.

#### Search
When searching for a specific key we follow a similar process as with when inserting. By comparing the key with the roots key and then carrying on down the tree. If we don't just want the first node but all nodes with this key, once the first node is found we carry on down the right subtree until it is empty.

#### Remove
When removing a node we distinguish between 3 different cases.

##### Leaf
We search for the node and then simply remove it, nothing complicated.

![binarySearchTreeRemoveLeaf](binarySearchTreeRemoveLeaf.png)

##### Node with 1 child
We search for the node to be removed and remove it. The child of the removed node then takes its place. Also nothing complicated.

![binarySearchTreeRemove1Child](binarySearchTreeRemove1Child.png)

##### Node with 2 children
We search for the node to be removed and remove it. We then look for the symmetrical (inorder) successor, which is the node in the right subtree that is the furthest left. We then remove the symmetrical successor which is wither case 1 or 2 and then replace the initially removed node with the symmetrical successor.

![binarySearchTreeRemove2Children](binarySearchTreeRemove2Children.png)
