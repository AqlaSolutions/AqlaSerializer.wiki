There are 3 collection formats:
* Enhanced (default) - own format incompatible with Protocol Buffers.
* Protobuf - Protocol Buffers format when all primitive types are packed (can read ProtobufNotPacked).
* ProtobufNotPacked - old Protocol Buffers format without packing support.

All of them are incompatible between each other (an exception is that changing ProtobufNotPacked to Protobuf is possible).

## Features

#### Format specifying

##### You can specify desired format on a type using an attribute. In this example `Persons` will be serialized using Protobuf collection format:

    [SerializableType(CollectionFormat = CollectionFormat.Protobuf)]
    class PersonList : List<string>
    {
     
    }

    [SerializableType]
    class Foo
    {
         [SerializableMember(1)]
         public PersonList Persons { get; set; }
    }

Or using code mapping:

    RuntimeTypeModel model = TypeModel.Create();
    model.Add(typeof(PersonList), true).CollectionFormat = CollectionFormat.Protobuf;

##### The specified mode may be overridden with a member attribute:

    [SerializableType]
    class Foo
    {
         [SerializableMember(5, CollectionFormat = CollectionFormat.Enhanced)]
         public PersonList Persons { get; set; }
    }

Or using code mapping:

    model.Add(typeof(Foo), true)[5]
        .SetSettings(x => x.V.Collection.Format = CollectionFormat.Enhanced);

##### For collection members it may be overridden like this:

    [SerializableType]
    class Foo
    {
         [SerializableMember(5)]
         [SerializableMemberNested(/* nested level: */ 1, CollectionFormat = CollectionFormat.Enhanced)]
         public List<PersonList> ListOfListOfPersons { get; set; }
    }

Or using code mapping:

    model.Add(typeof(Foo), true)[5]
        .SetSettings(x => x.V.Collection.Format = CollectionFormat = CollectionFormat.Enhanced,
             /* nested level: */ 1);

##### You may even specify different formats for member and nested level:

    [SerializableType]
    class Foo
    {
         [SerializableMember(5, CollectionFormat = CollectionFormat.ProtobufNotPacked)] // List<PersonList>
         [SerializableMemberNested(/* nested level: */ 1, CollectionFormat = CollectionFormat.Enhanced)] // PersonList
         public List<PersonList> ListOfListOfPersons { get; set; }
    }

Or using code mapping:

    model.Add(typeof(Foo), true)[5]
        .SetSettings(x => x.V.Collection.Format = CollectionFormat.ProtobufNotPacked);
    model.Add(typeof(Foo), true)[5]
        .SetSettings(x => x.V.Collection.Format = CollectionFormat.Enhanced,
             /* nested level: */ 1);

