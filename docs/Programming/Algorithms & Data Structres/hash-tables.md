# Hash tables
## General requirements
Imagine we want to be able to access data with O(1) using the data's key.

![hashTable](hashTable.png)

To be able to do so we need to generate a hash code from the key of the data. This in return then gives us a number. We then want to get an index in a hash table from this number by using a hash function. For this to be able to work 2 conditions need to be met. Firstly we need to be able to know if 2 objects are the same (equals()) secondly we need to be able to generate a hash code(hashCode()) from the objects key(can be a combination of attributes or just one).

Importantly here is the following

$$(a.equals(b)) \Rightarrow (a.hashCode() == b.hashCode())$$

So if 2 objects are the same then their hash Code must be the same as well. However if 2 hash codes are the same it does not necessarily mean that the objects are the same. If this happens we call it a collision.

## Hash function
We want the index to be calculated as fast as possible. We also from the above requirements want the same key to have the same index. We also want the hash codes and therefore the indices to be evenly distributed so that as little collusions happen as possible.

For the beggining we just decide to do the following

$$index = hash code \,\%\, table.length()$$

## Hash code
We went the generated hash code to be randomly spread across the entire range of an int. 

If the key is a 32-bit data type, like boolean, byte, short, int, char and float we can just take its value straight as an int.

If the key is a 64-bit data type, like long or double we do an XOR(Only true if they are different) between the two 32-bit parts.
```java
public int hashCode() {
	return (int)(value ^ (value >>> 32));
}
```

For strings you might think it would be a good idea to add the char values together. However this is not a good idea as for example AUS and USA would then have the same hash code. Instead we create a polynomial using the char values as coefficients. 
```java
public final class String {
	private final char value[];
	/** Cache the hash code for the string */
	private int hash; // Default to 0
	...
	public int hashCode() {
		int h = hash;
		if (h == 0 && value.length > 0) {
			char val[] = value;
			for (int i = 0; i < value.length; i++) {
				h = 31 * h + val[i];
			}
			hash = h;
		}
		return h;
	}
	...
}
```

## Java HashMap
A Java HashMap has always a power of 2 as size. This then leads to the map reserving twice as much memory then it actually needs in the worst case. The advantage is that it is very easy to calculate powers of 2 thanks to bit shifts. IT also allows us to change the hash function (hashCode() & 0x7FFFFFFF) % length to hashCode() & (length -1). The bitmask with 0x7FFFFFFF ensures that the hash code is positive.

```java
public HashMap (int initialCapacity) {
	int capacity = 1;
	while (capacity < initialCapacity)
	capacity <<= 1;
	table = new Entry[capacity];
}
private int indexFor(int h) {
	return h & (table.length - 1);
}
```

## Collision resolution
As mentioned before collisions can happen and we can't really avoid them. Which is why we need to come up with a way to deal with them.

### Seperate Chaining
When a collision happens we chain the elements together just like with a linked list. The advantage of this strategy is that it is very simple and the table never gets "full". The problem however is that it needs additional memory and the memory needs to be dynamic.
![seperateChaining](seperateChaining.png)

With this strategy our class for a HashMap would look something like this
```java
public class HashMap<K,V> implements Map<K,V> {
	Node<K,V>[] table;
	...
	static class Node<K,V> implements Map.Entry<K,V> {
		final K key;
		V value;
		Node<K,V> next;
		...
	}
}
```

If the table has the size m and we insert n elements. The probability of a collision is

$$\prod_{i=0}^{n-1}{\frac{m-i}{m}}$$

and therefor the probability for at least 1 collision is

$$1 - \prod_{i=0}^{n-1}{\frac{m-i}{m}}$$
### Open addressing

#### Linear probing
##### Double hashing
