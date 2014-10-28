##  Reference tracking
It was absolutely broken in protobuf-net. Think AqlaSerializer is a solution. 

Note that Protocol Buffers format restrictions still does not allow it to work in some cases. It will be improved in V2. Also do not try to reference tuple class instances from inside them. However things are much better when compared to protobuf-net.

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

## Platforms
Everything the same as in protobuf-net but support for CF 2, CF 3.5 and .NET 1.1 has been dropped.