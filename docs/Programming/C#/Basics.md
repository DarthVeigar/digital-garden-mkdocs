---
date updated: '2021-10-14T21:38:00+02:00'

---

# CLR stuff

CLR = Common Language Runtime
C# is a managed langauge because it compiles code into a so called managed code IL, Intermediate Language.
The CLR then converts the IL JIT(Just in time), prior to execution to native machine code.

# Commenting

```csharp
// This is a normal comment
/// This is a documentation comment
```

# Modifiers
`public` The code is accessible for all classes
`private`The code is only accessible within the same class
`protected`The code is accessible within the same class, or in a class that is inherited from that class. 
`internal`The code is only accessible within its own assembly, but not from another assembly. You will learn more about this in a later chapter
`readonly` This prevents a field from being modified after construction. A read-only field can be assigned only in its declaration or within the enclosing type’s constructor.
`const` A constant is evaluated statically at compile time and the compiler literally substitutes its value whenever used. A constant can be any of the built-in numeric types, bool, char, string, or an enum type.

# Namespaces

Namespaces allow for the logical grouping of related types, like packages in Java.
And  `using` is like import in Java.

## Aliasing
Namespaces can also be aliased to allow shorter writing
```csharp
using Dict = System.Collections.Generics.Dictionary<int, int>;
```

# Types
The object type is „The mother of all types“ just like in Java Object.
![[Pasted image 20211109130828.png]]

## Boxing
Converting a value type into a reference type wraps up the value of intOne from the stack in to a heap object.
```csharp
int intOne = 3;
object obj= intOne;
```      

## Unboxing
converting a reference type into a value type. Unwraps the value again.
```csharp
int intOne = (int) obj;
```

# Classes
```csharp
class Hello
{
	private string name; // private field so camelCase
	private void Greet() {...}
	public static void Main(string[] args) {...}
	static Hello() { /* static constructor */}
}
```      

## Static Fields
Static fields are Initialized before the static constructor is called and are called on the Class not the object.

## Propreties
Properties look like fields from the outside, but internally they contain logic, like
methods do. If only get is defined then it is a read-only property.

```csharp
public class Stock
{
	decimal currentPrice; // The private "backing" field
	public decimal CurrentPrice // The public property
	{
	get { return currentPrice; } // property accessors
	set { currentPrice = value; }
	}
}      

Stock msft = new Stock();
msft.CurrentPrice = 30;
msft.CurrentPrice -= 3;
Console.WriteLine (msft.CurrentPrice);
```
### Automatic properties
Compiler generates a private field internally and automatically does getter and setter like in java.
```csharp
class Data
{
	publicstringCreateDate{ get; set; } = DateTime.Now; // initial value
}
```

## Abstract classes
You can not create objects of absract classes. Abstract methods have no implementation and are implicitly virtual meaning the need to be overwritten by the subclass.
```csharp
abstract class Stream
{
	public abstract voidWrite(char ch);
	public void WriteString(strings)
	{
		foreach(char ch in s)
			Write(s);
	}
}

class File: Stream
{
	public override voidWrite(charch)
	{
		...
```

## Partial classes
 Visual Studio uses partial classes to separate generated code from written code into several files.
 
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
## Interfaces
Interface = only signatures, no implementation (apart from def. impl.). Interfaces may contain methods, properties, indexers, events (no fields, constants, constructors, destructors, operators or nested types).
Interface memebers are implicitly public abstract (virtual) and can extend other interfaces.
```csharp
      

public interface IList: ICollection, IEnumerable
{
	int Add(objectvalue); //methods
	bool Contains(objectvalue);
	bool IsReadOnly{ get; } //property
	object this[intindex] { get; set; } //indexer
	void Log(stringt) {Console.WriteLine(Prefix + t);} //default impl.
	static string Prefix=""; //static field
}
```
## Expression-bodied methods
A method that comprises a single expression, can be written as an expression-bodied method.
```csharpint 
Foo (int x) { return x * 2; }
int Foo (int x) => x * 2;
void Foo (int x) => Console.WriteLine (x); // Can also have void
```

# Variables and Parameters

Stack and the heap are the places where variables reside.

The stack is a block of memory for storing local variables and parameters. The stack grows and shrinks as a method or function is entered and exited.

The heap is the memory in which objects (i.e., reference-type instances) reside. The runtime has a garbage collector that periodically deallocates objects from the heap. An
unreferenced object is eventually collected by the garbage collector.

By default, arguments in C# are passed by value, this means that a copy of the value is created when passed to the method.

```csharp
class Test
{
	static void Foo (int p)
	{
		p = p + 1; // Increment p by 1
		Console.WriteLine (p); // Write p to screen
	}
	static void Main()
	{
		int x = 8;
		Foo (x); // Make a copy of x
		Console.WriteLine (x); // x will still be 8
	}
}
```

Passing a reference-type argument by value copies the reference, but not the object.

```csharp
class Test
{
	static void Foo (StringBuilder fooSB)
	{
		fooSB.Append ("test");
		fooSB = null; // copy of reference, doesn’t make sb null.
	}
	static void Main()
	{
		StringBuilder sb = new StringBuilder();
		Foo (sb);
		Console.WriteLine (sb.ToString()); // test
	}
}
```

## ref modifier

To pass by reference. ref modifier is required both when writing and when calling the method.

```csharp
class Test
{
	static void Foo (ref int p)
	{
		p = p + 1; // Increment p by 1
		Console.WriteLine (p); // Write p to screen
	}
	static void Main()
	{
		int x = 8;
		Foo (ref x); // Ask Foo to deal directly with x
		Console.WriteLine (x); // x is now 9
	}
}
```

## out modifier

An out argument is like a ref argument except for the following:
• It need not be assigned before going into the function.
• It must be assigned before it comes out of the function.
Most commonly used to get multiple return values.
`out _` tells the compiler a so called discard.

```csharp
class Test
{
	static void Split (string name, out string firstNames, out string lastName)
	{
		int i = name.LastIndexOf (' ');
		firstNames = name.Substring (0, i);
		lastName = name.Substring (i + 1);
	}
	static void Main()
	{
		string a, b;
		Split ("Stevie Ray Vaughan", out a, out b);
		// Or Split ("Stevie Ray Vaughan", out string a, out string b);
		// Or Split ("Stevie Ray Vaughan", out string a, out _);
		Console.WriteLine (a); // Stevie Ray
		Console.WriteLine (b); // Vaughan
	}
}
```

## in modifier

An in parameter is similar to a ref parameter except that value cannot be
modified by the method (doing so generates a compile-time error). This
is most useful when passing a large value type(some big struct) to the method because it allows the compiler to avoid the overhead of copying the argument prior to passing it in while still protecting the original value from modification.

## params modifier

Specify the params parameter modifier on the last parameter so that the method accepts any number of arguments of a particular type.

```csharp
class Test
	{
	static int Sum (params int[] ints)
	{
		int sum = 0;
		for (int i = 0; i < ints.Length; i++)
		sum += ints[i]; // Increase sum by ints[i]
		return sum;
	}
	static void Main()
	{
		int total = Sum (1, 2, 3, 4);
		Console.WriteLine (total); // 10
	}
}
```

## Optional parameters

```csharp
void Foo (int x = 23) { Console.WriteLine (x); }
```

## Named arguments

Go very well with optional parameters.

```csharp
void Foo (int x, int y) { Console.WriteLine (x + ", " + y); }
void Test()
{
	Foo (x:1, y:2); // 1, 2
}
```

## Ref locals and returns

A local variable that references an element in an array or field in an object.

```csharp
int[] numbers = { 0, 1, 2, 3, 4 };
ref int numRef = ref numbers [2];
numRef *= 10;
Console.WriteLine (numRef); // 20
Console.WriteLine (numbers [2]); // 20
```

You can also return a ref local, this is called a ref return. If you omit the ref modifier on the calling side, it reverts to returning an ordinary value.

```csharp
static string x = "Old Value";
static ref string GetX() => ref x; // This method returns a ref
static void Main()
{
	ref string xRef = ref GetX(); // Assign result to a ref local
	xRef = "New Value";
	Console.WriteLine (x); // New Value
}
```

# Conversions

Implicit conversions are allowed when both of the following are true:
• The compiler can guarantee that they will always succeed.
• No information is lost in conversion.
Otherwise you need to use an explicit conversion

```csharp
int x = 12345; // int is a 32-bit integer
long y = x; // Implicit conversion to 64-bit integer
short z = (short)x; // Explicit conversion to 16-bit integer
```

## Is Operator

checks whether an object is compatible with a given type and returns a Boolean. If the object reference is null it returns false.

```csharp
Object o = new Object();
Boolean b1 = (o is Object); // b1 is true.
Boolean b2 = (o is Employee); // b2 is false.
```

The is operator is typically used as follows. However this causes 2 checks which can have an effect on performance.

```csharp
if (o is Employee) {
	Employee e = (Employee) o;
}
```

It can also be used like this to make life easy:

```csharp
if(b is D a) 
{
     a.Foo("blBLA");
}
```

## As Operator

if o is compatible with the type returns a Employee as non-null reference to the same object. If o is not compatible with the type, returns null.
Warning `as` operator will never throw an exception!!!!

```csharp
Object o = new Object(); // Creates a new Object object
Employee e = o as Employee; // Casts o to an Employee
// The cast above fails: no exception is thrown, but e is set to null.
```

# Value Types versus Reference Types

Value types comprise most built-in types (all numeric types, char and bool) as well as custom `struct` and `enum` types. The content of a value-type variable or constant is simply a value.

Reference types comprise all class, array, delegate, and interface types. This includes string. They have two parts: an object and the reference to that object, multiple references can point to the same object. `null` means the reference points to no object.

# Conditional operator (ternary operator)

has the form `q ? a : b;` thus, if condition q is true, a is evaluated, else b is evaluated:

```csharp
static int Max (int a, int b)
{
	return (a > b) ? a : b;
}
```

# String interpolation

```csharp
int x = 4;
Console.Write ($"A square has {x} sides");
```

# Verbatim string literals

A verbatim string literal is prefixed with @ and does not support escape sequences and can also span multiple lines.

```csharp
string a1 = "\\\\server\\fileshare\\helloworld.cs";
string a2 = @"\\server\fileshare\helloworld.cs";

string escaped = "First Line\r\nSecond Line";
string verbatim = @"First Line
Second Line";
// True if your text editor uses CR-LF line separators:
Console.WriteLine (escaped == verbatim);
```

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

# Null operators

## Null-Coalescing Operator

The ?? operator is the null-coalescing operator. It says, “If the operand to the left is
non-null, give it to me; otherwise, give me another value.”

```csharp
string s1 = null;
string s2 = s1 ?? "nothing"; // s2 evaluates to "nothing"
```

### Null-Coalescing Assignment Operator

The ??= operator is the null-coalescing assignment operator. It says, “If the operand
to the left is null, assign the right operand to the left operand.”

```csharp
string s1 = null;
s1 ??= "something";
Console.WriteLine (s1); // something
s1 ??= "everything";
Console.WriteLine (s1); // something
// instead of 
if (myVariable == null) myVariable = someDefault;
```

## Null-Conditional Operator

The ?. operator is the null-conditional or “Elvis” operator. if the operand on the left is null, the expression evaluates to null instead of throwing a NullReferenceException.

```csharp
System.Text.StringBuilder sb = null;
string s = sb?.ToString(); // No error; s instead evaluates to null
// same as
string s = (sb == null ? null : sb.ToString());
```

You can also use the null-conditional operator to call a void method:

```csharp
someObject?.SomeVoidMethod();
```

If someObject is null, this becomes a “no-operation” rather than throwing a Null
ReferenceException.

## Nullable value types

```csharp
int? length = sb?.ToString().Length; // OK: int? can be null
```

# If/else

Same as Java.

# Switch

Same as Java.
When more than one value should execute the same code, you can list the common
cases sequentially:

```csharp
switch (cardNumber)
{
case 13:
case 12:
case 11:
	Console.WriteLine ("Face card");
	break;
default:
	Console.WriteLine ("Plain card");
	break;
}
```

## Switching on types

Switching on a type is a special case of switching on a pattern. Each case clause specifies a type upon which to match, and a variable upon which to assign the typed value if the match succeeds (the “pattern” variable). The compiler lets us consume the pattern variables only in the when clauses.

```csharp
switch (x)
{
	case int i:
		Console.WriteLine ("It's an int!");
		Console.WriteLine ($"The square of {i} is {i * i}");
		break;
	case string s:
		Console.WriteLine ("It's a string");
		Console.WriteLine ($"The length of {s} is {s.Length}");
		break;
}
```

You can predicate a case with the when keyword:

```csharp
case bool b when b == true: // Fires only when b is true
```

## Switch expressions
Switches can also switch on multiple values.
```csharp
string module = "ecnf";
char grade = ‘B’;
string msg= (module, grade) switch
{
	("ecnf",’A’) => "Congrats, regards Yves Senn",
	("ecnf",’B’) => "Very good, regards Yves Senn",
	("ecnf",’C’) => "Good job, regards Yves Senn",
	("oop1",’A’) => "Nice one, regards Dieter Holz",
	("oop1",’B’) => "Well done, regards Dieter Holz",
	("oop1",’C’) => "Good job, regards Dieter Holz",
	_ => throw new InvalidArgumentException() // equivalent to default
}
```

# While and do While

Same as Java.

# For

Same as Java.

## Foreach

The foreach statement iterates over each element in an enumerable object.

```csharp
foreach (char c in "beer")
	Console.WriteLine(c);
```

# Jump statements

## Break

Same as Java. The break statement ends the execution of the body of an iteration or switch statement.

## Continue

The continue statement forgoes the remaining statements in a loop and makes an
early start on the next iteration.

## Goto

The goto statement transfers execution to another label within a statement block. Or within a switch statement.

```csharp
int i = 1;
startLoop:
if (i <= 5)
{
	Console.Write (i + " ");
	i++;
	goto startLoop;
}
goto case case-constant; // (Only works with constants, not patterns) like 12
```