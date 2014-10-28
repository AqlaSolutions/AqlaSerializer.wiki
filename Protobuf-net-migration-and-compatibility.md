I want to make the migration as much easy as I can so AqlaSerializer supports all the protobuf-net attributes. 

As AqlaSerializer is basically a fork of protobuf-net, it's checked against the same tests. The behavior should be practically the same as it passes practically all protobuf-net tests which are not related to its write format.

Be aware that so you can't serialize objects with protobuf-net and than deserialize them with AqlaSerializer. The same for an opposite.

You don't need to remove protobuf-net reference and can use both AqlaSerializer and protobuf-net in the same project.
