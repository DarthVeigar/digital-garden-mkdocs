# Basic Set theory
A **set** is a collection of distinct objects. 
A set simply specifies the contents, the order is not important. $\{1,2,3\}$ is the same as $\{3,1,2\}$.

A set doesn't have to contain numbers, you could for example have a set of the base colors $\{red,green,blue\}$ you are not limited in this regard, Important is that they are distinct.

If we have the set $A=\{a,b,c\}$. To indicate that and object is an **element/member** of the set $A$ you write $a \in A$.
To indicate that an object is not an element of a set you write $z \notin A$.

Sets are characterized by their elements. Thus, two sets are only equal if they have exactly the same elements. If $B=\{a,b,c\}$ then $A=B$. However $C=\{a,b,c,d\}$ and therefore $A \neq C$.

There is only one set with no elements at all, the **empty set**, and is represented by the symbol $\emptyset$. You may also see $\{\}$ being used.

## Sub and superset

$A$ is a **subset** of a set $B$ if all elements of $A$ are also elements of $B$. $B$ is then a so called **superset** of $A$. 

In the above case It is possible for $A$ and $B$ to be equal. if they are unequal but a subset, then $A$ is a so called **proper subset** of $B$.

The notations for the relations mentioned above can be very different see [here](https://en.wikipedia.org/wiki/Subset#%E2%8A%82_and_%E2%8A%83_symbols).
I will however be using the following notations:

- For $A$ is a **subset** of $B$: $A \subseteq B$
- For $B$ is a **superset** of $A$: $B \supseteq A$
- For $A$ is a **proper subset** of $B$: $A \subset B$
- For $B$ is a **proper superset** of $A$: $B \supset A$

It's a big help if you imagine sets as circles by doing so you can easily visualize things like the following:
![subsetAndProperSubset](Subsets-and-proper-subsets.png)

Notice that $\emptyset \subseteq A$, for any set $A$.

## Basic set operations
There are several fundamental operations for constructing new sets from given sets.
### Union
Two sets can be joined together, this results in the so called **union** of $A$ and $B$. This is written as $A \cup B$. The union is the set containing all elements that are in $A$ or $B$ or both.
![union|200](union.png)

???+ ad-example "Union examples"
	
	Some simple examples:
	
	$$\begin{align*}
	\{1,2\} \cup \{1,2\} &= \{1,2\} \\
	\{1,2\} \cup \{2,3\} &= \{1,2,3\} \\
	\{1,2,3\} \cup \{3,4,5\} &= \{1,2,3,4,5\}
	\end{align*}$$
		
--- admonition

### Intersection
### Difference
### Complements
### Cartesian product