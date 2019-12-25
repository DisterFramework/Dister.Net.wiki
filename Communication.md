# Communication
Communication is done via Communicators. Communicator MUST be specified in ServiceBuilder
Example:
```csharp
new ServiceBuilder<MyService>(new MyService())
    .WithCommunicator(new MyCommunicator<MyService>())
```
Dister.Net ships with SocketCommunicator for master and worker service