# Lambda
Lambda expressions are just another way to write methods.
```csharp
static bool SomePredicate(Point p)
{
	return p.X * p.Y> 100000;
}
Predicate<Point> d = SomePredicate;
      
Predicate<Point> d = delegate(Pointp)
{
	return p.X*p.Y> 100000;
};
      
Predicate<Point> d = p => p.X* p.Y> 100000;
```

## Closures
A lambda expression may use variables defined outside its context («outer variables»). here factor
```csharp
void doSomething()
{
	var factor = 2;
	Func<int, int> multiplier= n => n * factor;
	Console.WriteLine(multiplier(3)); //6
}
```
Be careful!! Writes the current value of i and not the value of i back when the delegate was created. 
```csharp
var actions = newList<Action>();
for(var i = 0; i < 10; i++)
	actions.Add(() => Console.WriteLine(i));
foreach(var action in actions)
	action(); // 101010101010101...
```
The solution to this is to declare a new “inner variable" for each iteration to be captured, instead of a single “outer variable" which is captured only once.
```csharp
for(var i = 0; i < 10; i++)
{
	varj = i; //each iteration gets its own,new variable j
	actions.Add(() => Console.WriteLine(j));
}
```

# LINQ
LINQ = Language INtegrted Query are just like streams in Java.
LINQ features can be used in a C# program by importing the `System.Linq` namespace.

LINQ is executed when **results are accessed**, not when the query is created.
Execution happens when:
 - iterating over results
 - calling immediate execution methods like toList, Count etc.

**_NEVER modify_**state using LINQ!!!

## Method & Query Syntax
Method syntax resembles most other C# method calls, while query syntax resembles SQL.
Query must begin with `from` clause, and end with `select` or `group` clause
Between first `from` clause and last `select/group` clause, it can contain one or more of the following clauses:Where, Orderby, Join, Let, From, Into
```csharp
// Method syntax  
var custQuery2 = customers.Where(cust => cust.City == "London");  
  
// Query syntax  
var custQuery =   
	from cust in customers   
	where cust.City == "London"   
	select cust;
// Mix
var results = (from c in Comedians
	
	select c).Count();
```

## Cheasheet
```csharp
// **** AGGREGATE ****
data.Count() // The count of items
data.Count(x => x.Condition == true) // Count items which pass criteria
data.Sum (x => x.Value); // Sum of all items
data.Min(x => a.Value); // Min value
data.Max(x => a.Value); // Max value
data.Average(x => a.Value); // Average
data.Select(x => new { A = x.Name, B = x.Min(x.Value))} // Nested Aggregate

data.GroupBy( x => x.Type).Select( y => new { Key = y.Key, 
	Average = y.Average ( z => z.Value ) } ); // Grouped Aggregate

// **** CONVERSIONS ****
data.ToArray(); // Convert to Array
data.ToList(); // Convert to List
data.ToDictionary( x=> x.Name ); // Convert to Dictionary keyed on Name
// **** ELEMENT ****

data.First() // Returns the first element
data.First( x=> x.Type == Types.A ) // Returns the first element passing the condition
data.FirstOrDefault() // Returns the first element or default
data.FirstOrDefault( x => x.Type == Types.B ) // Returns the first element passing the condition or default

data.Last() // Returns the last element
data.Last( x=> x.Type == Types.A ) // Returns the last element passing the condition
data.LastOrDefault( ) // Returns the last element or default*
data.LastOrDefault( x => x.Type == Types.B ) // Returns the last element passing the condition or default*

data.ElementAt(0) // Returns the element at position 0

// **** FILTERS ****

data.Where(x => x.Type == Types.A) // Returns all elements passing the condition

data.Where(( x, index) => index <= 4 && x.Type == Types.A) // The elements index can be passed into the delegate

// **** GENERATION ****
Enumerable.Range(1, 10); // Creates collection of 10 items between 1 and 10
Enumerable.Repeat(1, 10); // Creates a collection of 10 1s.

// **** GROUPING ****

// Grouping is not like SQL where columns have to be aggregates or wihtin the group list; you group the elements into a list for each group

data.GroupBy (x => x.Type)
	.Select (grp => new { Key = grp.Key, Value = grp.Count ()}); // Group with 		count of data

data.GroupBy (x => x.Type)
	.Select (grp => new { Key = grp.Key, Value = grp.OrderBy (x => x.Name)}); // Create a collection of elements ordered by name for each group of Type

// **** ORDERING ****

data.OrderBy (x => x.Name); // Order by Name ASC
data.OrderBy (x => x.Name).ThenBy (x => x.Age); // Order by Name ASC the Age ASC
data.OrderBy (x => x.Name).ThenByDescending (x => x.Age); // Order by Name ASC then Age DESC
data.OrderByDescending (x => x.Name); // Order by Name DESC

data.OrderBy (x => x.Name).Reverse (); // Reverse elements

// **** PARTITIONING ****

data.Take (3); // Take 3 items
data.Skip (3); // Skip 3 items

data.TakeWhile (x=>x.Type ==Types.A); // Take all the items while the condition is met
data.SkipWhile (x=>x.Type ==Types.A); // Skip all the items while the condition is met

// **** PROJECTION ****

data.Select (x => x.Name); // Select collection of a column

data.Select (x => new { Name = x.Name, Age = x.Age }); // Select a collection of columns through an anonymus type

data.SelectMany (x => x.Children) // SelectMany flattens collections into one collection

// **** QUANTIFIERS ****

data.Any (x => x.Type == Types.TypeA); // Returns True/False if any element meets the condition

data.All (x => x.Type == Types.TypeA); // Returns True/False if all the elements meet the condition

// **** SET ****

data.Distinct (); // Returns a collection of distinct elements

data.Intersect(dataTwo); // Returns the union / intersection of data; elements in both collections

data.Except(dataTwo); // Returns elements in data which are not in dataTwo

data.Concat(dataTwo); // Concatonates both collections; appends dataTwo to data

data.SequenceEqual(dataTwo)); // Returns True if data has the same data and sequence of dataTwo

data.Join(dataTwo, // Joins the data together like SQL join

x => x.Type, // Join field on data

y => y.Type, // Join field on dataTwo

( d1, d2 ) => new { Name = d1.Name, Type = d1.Type, Desc = d2.Descripion} ); // Selection criteria

data.Distinct (new AComparer ()). // Distinct with providing an equality provider

public class AComparer : IEqualityComparer<A>

{

public bool Equals (A x, A y) { return a == a;}

public int GetHashCode (A obj) { return obj.GetHashCode(); }

}
```