# Serialization
Message serialization is done via Serializers. Serializer MUST be specified in ServiceBuilder and every DisterService MUST use same serializer.
```csharp
new ServiceBuilder<MyService>(new MyService())
    .WithSerializer(new MySerializer())
```
Dister.Net ships with JsonSerializer that is simple wrapper to Newtonsoft.Json library