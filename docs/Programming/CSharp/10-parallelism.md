# Parallelism
Multithreading = Use of multiple threads
Concurrency = Order in which multiple tasks execute is not determined
Parallelism = Simultaneous execution (e.g. on multiple cores)

```csharp
class Printer {
  char ch;
  int sleepTime
  public Printer(char c, int t) {
    ch = c;
    sleepTime = t;
  }
  public void Print() {
    for (var i = 0; i < 100; i++) {
      Console.Write(ch);
      Thread.Sleep(sleepTime)
    }
  }
}
class Test {
  static void Main() {
    var a = new Printer('.', 60);
    var b = new Printer('*', 70);
    new Thread(() => a.Print()).Start();
    new Thread(() => b.Print()).Start();
  }
}
```

![threadStatus](threadStatus.png)

## Thread types
Foreground thread = Program will not terminate as long as at least one foreground thread is running
 
Background thread = Background threads do not prevent the program from terminating
```csharp
var bgThread = new Thread(…);
bgThread.IsBackground = true;
bgThread.Start();
```