Logging is done via LogAggregators. LogAggegator can be specified in ServiceBuilder but it's optional
```csharp
new ServiceBuilder<MyService>(new MyService())
    .WithLogAggregator(new MyLogAggregator<MyService>())
```