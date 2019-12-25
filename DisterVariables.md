# DisterVariables
DisterVariables are accessible from any service in cluster.
## DisterVariable
DisterVariable is TV type variable accessible from any servie.
### Example
```cs
var x = DisterVariable<int>("myVar");
x.Set(1337);
x.Get(); // Returns 1337 unless other service change it
```
## DisterQueue
DisterQueue is simple TV type queue accessible from any servie.
### Example
```cs
var q = DisterQueue<string>("myQueue");
q.Enqueue("foo");
q.Dequeue(); // Returns "foo" unless other service dequeue before
```
## DisterDictionary
DisterDictionary is simple dictionary of TK type key and TV type value accessible from any servie.
### Example
```cs
var d = DisterDictionary<int, string>("myDict");
d[12] = "foo";
d[12]; // Returns "foo" unless other service change it
```