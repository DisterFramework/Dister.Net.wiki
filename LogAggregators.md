# LogAggregators
Logging is done via LogAggregators. LogAggegator can be specified in ServiceBuilder but it's optional
### Example
```csharp
new ServiceBuilder<MyService>(new MyService())
    .WithLogAggregator(new MyLogAggregator<MyService>())
```
## Implemented LogAggregators
Dister.Net ships with MasterStoredLogAggregator for master and worker service.
### Example
```csharp
//Master
new MasterMasterStoredLogAggregator<T>();
//Worker
new WorkerMasterStoredLogAggregator<T>();
```
## Creating own LogAggregator
To create own LogAggregator you have to create class that inherits from LogAggregator class.
### Example
```csharp
class OwnLogAggegator<T> : LogAggregator<T>
{
    public override void Log(LogLevel logLevel, int eventId, object message)
    {
        ...
    }
}
```
