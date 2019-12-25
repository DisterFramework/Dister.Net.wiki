# Serialization
Message serialization is done via Serializers. Serializer MUST be specified in ServiceBuilder and every DisterService MUST use the same serializer.
### Example
```csharp
new ServiceBuilder<MyService>(new MyService())
    .WithSerializer(new MySerializer())
```
## Implemented Serializers
Dister.Net ships with JsonSerializer that is a simple wrapper to Newtonsoft.Json library
### Example
```csharp
new JsonSerializer();
```
## Creating own Serializer
To create own Serializeryou have to create class that inherits from ISerializer interface.
### Example
```csharp
class OwnSerializer : ISerializer
{
    public T Deserialize<T>(string s)
    {
        ...
    }
    public object Deserialize(string s, Type type)
    {
        ...
    }
    public string Serialize(object o)
    {
        ...
    }
}
```

