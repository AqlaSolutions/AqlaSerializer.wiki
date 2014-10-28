The current V1 is compatible with Google Protocols Buffers as much as protobuf-net. See tools/bcl.proto for introduced types description.

Note that all root objects are wrapped inside NetObjectProxy type. This is a key difference from protobuf-net that makes its format incompatible with AqlaSerializer.

The next future V2 will NOT support Google Protocols Buffers format and use own format instead. It's possible that V1 will be still supported in a seperate branch.

Protogen was removed from the project. You can still download it from the protobuf-net [repository](https://github.com/mgravell/protobuf-net) and use it to generate C# classes with protobuf-net attributes which are supported by AqlaSerializer. In this case you also need to reference the original protobuf-net dll.