In short, protobuf-net serializes <b>data</b> but AqlaSerializer is intended to serialize <b>objects</b>. What the difference? Data serializers don't care much about language runtime specifics like references, inheritance, etc. In contrast, an object serializer should take such things into account.

##  Reference tracking
It was absolutely broken in protobuf-net. Are you tired of endless ProtoExceptions like "Internal error; a key mismatch occurred"? Think AqlaSerializer is a solution. 

Note that there are still a few minor issues and it's hard to deal with references to immutable types from inside them. However things are much better when compared to protobuf-net.

For Aqla and third party attributes AsReference option is used by default.

Also null support is automatically used where possible.

Null arrays (lists) are not treated as empty anymore.

## Attributes
To allow users reference both protobuf-net dll and AqlaSerializer I introduced new attributes in AqlaSerializer namespace. I want to make the migration as much easy as I can so AqlaSerializer supports all the protobuf-net legacy attributes. You don't need to remove protobuf-net reference and can use both AqlaSerializer and protobuf-net in the same project. Legacy attributes are supported when you reference protobuf-net.dll.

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

Attributes behavior is controlled by a current <a href="https://github.com/AqlaSolutions/AqlaSerializer/wiki/Changing-auto-add-behavior">auto-add behavior</a>.

#### Implicit Fields
AqlaSerializer new attributes have improved behavior which you need to take into account when migrating: `SerializableType` assumes `ImplicitFields` behavior by default which means all properties of type are considered serializable automatically (even with no explicit `SerializableMember` attribute). You can change this with `SerializableType.ImplicitFields` property.

The legacy attributes are not affected by this.

And there are more `ImplicitFields` options are available now.

## Tests
As AqlaSerializer is basically a fork of protobuf-net, it's checked against the same tests. The behavior should be nearly the same for legacy attributes as it passes practically all protobuf-net tests which are not related to its write format.

## Compatibility
Be aware that you can't serialize objects with protobuf-net and than deserialize them with AqlaSerializer. The same for an opposite. AqlaSerializer V1 still uses Google Protocol Buffers binary protocol and will be supported in "compatibility mode" in next versions (you can't just take any proto definition and deserialize it but you can make the definition in AqlaSerializer and it will work on both sides). Also the Protocol Buffers format support may be dropped in very future versions because we target .NET in 1st place and will optimize for it. See <a href="https://github.com/AqlaSolutions/AqlaSerializer/wiki/Protocol-Buffers-compatibility">the dedicated wiki page</a>.

## Platforms
Everything is the same as in protobuf-net but support for CF 2, CF 3.5, Windows Phone 7 and .NET 1.1 has been dropped.

## Other
vdproj installation project has been removed.