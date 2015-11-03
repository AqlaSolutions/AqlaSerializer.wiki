In short, protobuf-net serializes <b>data</b> but AqlaSerializer is intended to serialize <b>objects</b>. What the difference? Data serializers don't care much about language runtime specifics like references, inheritance, etc. In contrast, an object serializer should take such things into account.

##  Reference tracking
It was absolutely broken in protobuf-net. Think AqlaSerializer is a solution. 

Note that Protocol Buffers format restrictions still does not allow it to work in some cases. It will be improved in V2. Also do not try to reference tuple class instances from inside them. However things are much better when compared to protobuf-net.

For Aqla and third party attributes AsReference option is used by default.

Also null support is automatically used where possible. Data size overhead on this will be removed in V2 with the new binary format.

Null arrays and lists are not treated the same anymore (may be not released yet, see commits).

### Adding types
#### Default behavior
This thing has been refactored out of _RuntimeTypeModel_. You can create your own _IAutoAddStrategy_ and inject it into model (_AutoAddStrategy_ property). You can even support any custom attributes. Note that it's required to inherit from _DefaultAutoAddStrategy_ so you have access to some important protected methods.

_ImplicitFallbackMode_ property on _AutoAddStrategy_ allows you to setup _ImplicitFields_ behavior for not recognized types (which don't have attributes and can't be treated as tuples).

By default subtypes are automatically registered to their base types as with _ProtoInclude_ attribute (if they were not registered before). All member types are automatically registered too.

Use _RuntimeTypeModel.Add(Assembly)_ or _Add(Type[])_ to add all types with all dependencies included. 

Because subtypes have automatically generated field numbers it's required to export/import them if you want your _RuntimeTypeModels_ to "understand" each other: _Serialize(ExportTypeRelations()) - ImportTypeRelations(Deserialize())_ . All the subtypes are imported in the correct order so they have the same field numbers as in their original model. Remember that the import/export functionality does not synchronize fields but only subtypes. The point of this is the fact that property numbers don't depend on the type adding order but subtype numbers do.

As an alternative you can just add types in the same order for both _RuntimeTypeModels_ or specify derived types field numbers with _SerializeDerivedType_ attribute.

Precompilation bakes subtype numbers into dll so import/export is only needed for _RuntimeTypeModel_ .

Look via _IntelliSense_ to find additional settings like you can disable some of default behaviors.

#### Implicit Fields
This option is enabled by default for SerializableType attribute. 
Properties that can't be set will not be added with ImplicitFields.
Added more ImplicitFields options.

#### System.Serializable attribute
You can enable _System.Serializable_ attribute support by modifying _DefaultAutoAddStrategy.AcceptableAttributes_ property. For this attribute ImplicitFields.AllFields mode is used. You don't need to remove protobuf-net reference and can use both AqlaSerializer and protobuf-net in the same project.

## Attributes
To allow users reference both protobuf-net dll and AqlaSerializer I introduced new attributes in AqlaSerializer namespace. I want to make the migration as much easy as I can so AqlaSerializer supports all the protobuf-net legacy attributes. You don't need to remove protobuf-net reference and can use both AqlaSerializer and protobuf-net in the same project. Legacy attributes are supported when you reference protobuf-net.dll.

AqlaSerializer attributes have improved behavior which you need to take into account when migrating: [SerializableType] assumes ImplicitFields behavior by default which means all properties of type are considered serializable automatically (even with no explicit [SerializableMember] attribute). You can change this with SerializableType.ImplicitFields property.

<table>
<tr><th>AqlaSerializer.dll</th><th>protobuf-net.dll</th>
<tr><td>SerializableType</td><td>ProtoContract</td>
<tr><td>SerializeDerivedType</td><td>ProtoInclude</td>
<tr><td>(Partial)SerializableMember</td><td>Proto(Partial)Member</td>
<tr><td>(Partial)NonSerializableMember</td><td>Proto(Partial)Ignore</td>
<tr><td>(Before|After)(Des|S)erializationCallback</td><td>Proto(Before|After)(Des|S)erialization</td>
<tr><td>SurrogateConverter</td><td>ProtoConverter</td>
<tr><td>BinarySerializationBehavior</td><td>ProtoBehavior</td>
</table>

## Tests
As AqlaSerializer is basically a fork of protobuf-net, it's checked against the same tests. The behavior should be nearly the same for legacy attributes as it passes practically all protobuf-net tests which are not related to its write format.

## Compatibility
Be aware that you can't serialize objects with protobuf-net and than deserialize them with AqlaSerializer. The same for an opposite. V1 still uses Google Protocol Buffers binary protocol but that's going to be changed in V2 because we target .NET in 1st place and can optimize for it. See <a href="https://github.com/AqlaSolutions/AqlaSerializer/wiki/Protocol-Buffers-compatibility">the dedicated wiki page</a>.

## Platforms
Everything is the same as in protobuf-net but support for CF 2, CF 3.5 and .NET 1.1 has been dropped.

## Other
vdproj installation project has been removed.