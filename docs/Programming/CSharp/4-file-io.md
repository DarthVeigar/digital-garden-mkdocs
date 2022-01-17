# Filo I/O
# Working with file streams
Using is the same as in Java try-with resources it automatically closes and disposes of the resource.
```csharp
using(varstream = new FileStream("test.txt", FileMode.Create))
{
	Console.WriteLine(stream.CanRead); // true
	Console.WriteLine(stream.CanWrite); // true
	Console.WriteLine(stream.CanSeek); // true
	stream.WriteByte(201);
	stream.WriteByte(210);
	stream.Position= 0;
	Console.WriteLine(stream.ReadByte());
}
```

# Reading and writing to .txt
```csharp
using(var writer = new StreamWriter("text.txt"))
{
	writer.WriteLine("First line.");
	writer.WriteLine("Last line.");
}

using(var reader = new StreamReader("text.txt"))
{
	Console.WriteLine(reader.ReadLine());
	Console.WriteLine(reader.ReadLine());
}
```