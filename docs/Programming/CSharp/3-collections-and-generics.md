# Collections and Generics
# Arrays

Whether an array element type is a value type or a reference type has important performance implications. Value type they all get given the default value, where as reference they all have null references.

```csharp
char[] vowels = new char[5]; // Declare an array of 5 characters
char[] vowels = new char[] {'a','e','i','o','u'};
char[] vowels = {'a','e','i','o','u'};
```

## Simplified Array Initialization

Can be done even simpler with var, but shit readability.

```csharp
char[] vowels = {'a','e','i','o','u'};
int[,] rectangularMatrix =
{
	{0,1,2},
	{3,4,5},
	{6,7,8}
};
int[][] jaggedMatrix =
{
	new int[] {0,1,2},
	new int[] {3,4,5},
	new int[] {6,7,8,9}
};
```

## Indices

Indices let you refer to elements relative to the end of an array, with the ^ operator.

```csharp
char[] vowels = new char[] {'a','e','i','o','u'};
char lastElement = vowels [^1]; // 'u'
char secondToLast = vowels [^2]; // 'o'
Index first = 0;
Index last = ^1;
char firstElement = vowels [first]; // 'a'
char lastElement = vowels [last]; // 'u'
```

## Ranges

Ranges let you “slice” an array by using the .. operator. Second number in the range is exclusive.

```csharp
char[] firstTwo = vowels [..2]; // 'a', 'e'
char[] lastThree = vowels [2..]; // 'i', 'o', 'u'
char[] middleOne = vowels [2..3]; // 'i'
char[] lastTwo = vowels [^2..]; // 'o', 'u' can also be combined with indices

Range firstTwoRange = 0..2;
char[] firstTwo = vowels [firstTwoRange]; // 'a', 'e'
```

## Rectangular arrays

```csharp
int[,] matrix = new int[3,3];
int[,] matrix = new int[,] # Initialized
{
	{0,1,2},
	{3,4,5},
	{6,7,8}
};
```

## Jagged arrays

Jagged arrays are declared using successive square brackets to represent each
dimension. Each inner array is implicitly initialized to null. You must manually create each inner array.

```csharp
int[][] matrix = new int[3][];
int[][] matrix = new int[][]
{
	new int[] {0,1,2},
	new int[] {3,4,5},
	new int[] {6,7,8,9}
};
```
## Indexers
 ```csharp
class Sentence
{
	string[] words = "The quick brown fox".Split();
	public string this [int wordNum]
	{
		get { return words [wordNum];}
		set { words [wordNum] = value;}
	}
}
      

Sentence s = new Sentence();
Console.WriteLine (s[3]); // fox
s[3] = "kangaroo";
Console.WriteLine (s[3]); // kangaroo
```
### Using indices and ranges with indexers
 ```csharp
public string this [Index index] => words [index];
public string[] this [Range range] => words [range];

// Enables this
Sentence s = new Sentence();
Console.WriteLine (s [^1]); // fox
string[] firstTwoWords = s [..2]; // (The, quick)
 ```
## Generics
Similar to Java Generics.
```csharp
classBuffer<TElement, TPriority>
{
	privateTElement[] data;
	privateTPriority[] prio;
	publicvoidPut(TElementx, TPriorityprio) {...}
	publicvoidGet(outTElementx, outTPriorityprio) {...}
}

var a = new Buffer<int,int>();
a.Put(100, 0);
int elem, prio;
a.Get(out elem, out prio);
```
Bounding with:      
```csharp
public class BaseClass<T> where T : ISomeInterface
```
