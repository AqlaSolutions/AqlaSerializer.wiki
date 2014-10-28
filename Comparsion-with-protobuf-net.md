##  Reference tracking
It was absolutely broken in protobuf-net. Think AqlaSerializer is a solution. 

Note that Protocol Buffers format restrictions still does not allow it to work in some cases. It will be improved in V2. Also do not try to reference tuple class instances from inside them. However things are much better when compared to protobuf-net.

For Aqla attributes AsReference option is used by default.

## Null support
Now it's automatically used where possible. Data size overhead on this will be removed in V2 with new binary format.

## Attributes
To allow users reference both protobuf-net dll and AqlaSerializer I introduced new attributes in AqlaSerializer namespace. Legacy attributes are supported when you reference protobuf-net.dll.
<table>
<tr><th>AqlaSerializer.dll</th><th>protobuf-net.dll</th>
<tr><td>SerializableType</td><td>ProtoContract</td>
<tr><td>SerializeDerivedType</td><td>ProtoInclude</td>
<tr><td>(Partial)SerializableMember</td><td>Proto(Partial)Member</td>
<tr><td>(Partial)NonSerializableMember</td><td>Proto(Partial)Ignore</td>
<tr><td>(Before|After)(Des|S)erializationCallback</td><td>Proto(Before|After)(Des|S)erialization</td>
<tr><td>SurrogateConverter</td><td>ProtoConverter</td>
</table>

### Implicit Fields
This option is enabled by default for SerializableType attribute.

### Default behavior for adding types
This thing has been refactored out of _RuntimeTypeModel_. You can create your own _IAutoAddStrategy _and inject it into model (_AutoAddStrategy_ property). You can even support any custom attributes. Note that it's required to inherit from _DefaultAutoAddStrategy _so you have access to some important protected methods.

Use _TypeModel.DefaultAutoAddStrategy_ to get DefaultAutoAddStrategy that is used for _TypeModel.Default_.

_ImplicitFallback _property on _AutoAddStrategy_ allows you to setup _ImplicitFields_ behavior for not recognized types (which don't have attributes and can't be treated as tuples).

By default all subtypes are automatically registered in base types as with ProtoInclude attribute (if they were not registered before). 

Also by default all member types are automatically registered too. So you can use _RuntimeTypeModel.Add(Assembly)_ or _Add(Type[])_ to add all types with dependencies included. Then you can transfer _RuntimeTypeModel.Types_ (with _Serialize<Type[]>_) to another RuntimeTypeModel where you call _InitializeWithExactTypes_ to load all the types in the same order so they have the same keys.

DefaultAutoAddStrategy have some additional settings, just look through IntelliSense. For an example you can disable some of default behaviors.

## Platforms
Everything the same as in protobuf-net but support for CF 2, CF 3.5 and .NET 1.1 has been dropped.

Vdproj installation project has been removed.