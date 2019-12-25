# ThreadSafe Variables
Dister.Net comes with ThreadSafe Variables that are safe for multithreading, networking, and parallel computing.
## ThreadSafeInt32
### Example
```csharp
var x = new ThreadSafeInt32(4);
x = 2;
x.Add(2);
x.Sub(1);
x.Increment();
x.Get(); // Returns 4
```
## ThreadSafeDouble
### Example
```csharp
var x = new ThreadSafeDouble(2.5);
x.Add(0.5);
x.Sub(1.5);
x.Get(); // Returns 1.5
```

## ThreadSafeBool
### Example
```csharp
var x = new ThreadSafeBool(true);
x.Flip();
x.Get(); // Returns false
x.Set(true);
x.Get() // Returns true
```

## ThreadSafeString
### Example
```csharp
var x = new ThreadSafeString("Foo");
x.Append("Bar");
x.Get(); // Returns "FooBar"
x.Set("Foo");
x.Get(); // Returns "Foo"
```

## ThreadSafeVariable<T>
### Example
```csharp
var x = new ThreadSafeVariable<MyClass>(new MyClass());
x = x.Get().DoSomething();
x = x.Get().DoSomethingElse();
```
