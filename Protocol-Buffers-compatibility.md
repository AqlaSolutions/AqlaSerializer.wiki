The current V1 is compatible with Google Protocols Buffers as much as protobuf-net. See tools/bcl.proto for introduced types description.

Note that all root objects are wrapped inside NetObjectProxy type. This is a key difference from protobuf-net that makes its format incompatible with AqlaSerializer.

The next future V2 will support Google Protocols Buffers format as an option and it won't be compatible with protobuf-net.

Protogen is going to be returned to the project. You can still download it from the protobuf-net [repository](https://github.com/mgravell/protobuf-net) and use it to generate .NET classes from .proto files. In this case you also need to reference the original protobuf-net dll to be able to use its attributes.