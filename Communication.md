# Communication
Communication is done via Communicators. Communicator MUST be specified in ServiceBuilder.
## Example:
```csharp
new ServiceBuilder<MyService>(new MyService())
    .WithCommunicator(new MyCommunicator<MyService>());
```
## Implemented communicators
### SocketCommunicator
Dister.Net ships with SocketCommunicator for master and worker service.
#### Example
```csharp
//Master
new MasterSocketCommunicator();
//Worker
new WorkerSocketCommunicator("master_hostname");
```
## Createing own communicator
To create own communicator you have to create class that inherits from Communicator class.
### Example
```csharp
class MyOwnCommunicator<T> : Communicator<T>
{
        internal override Maybe<TM> GetResponse<TM>(MessagePacket messagePacket) 
        {
            ...
        }
        internal override void SendMessage(MessagePacket messagePacket)
        {
            ...
        }
}
```