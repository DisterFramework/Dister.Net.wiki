# Modules
Module is any object that inherits from Module class. Module has access to service properties. Module can declare Start function that will be called by Run function in ServiceBuilder. Communicators and LogAggergators are also modules.
### Example
```cs
class MyModule<T> : Module<T>
{
    void Start()
    {
        // Do something
    }
}
// In main
new ServiceBuilder<MyService>()
    .WithModule(new MyModule<MyService>());
```