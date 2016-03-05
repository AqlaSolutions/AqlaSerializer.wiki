There are two possible formats:

* Compact - plain Google Protocol Buffers format without null support and reference tracking.
* Enhanced - not compatible with `Compact`, reading is compatible between different enhanced write modes:
 * MinimalEnhancement - has null support but still can be applied to non-nullable types.
 * Reference - adds reference tracking, includes MinimalEnhancement.
 * LateReference - indicates that the value should not be traversed recursively, includes Reference.

#### Format specifying

##### You can specify desired mode on a type with an attribute. In this example `Person` will be always serialized with null support:

    [SerializableType(ValueFormat.MinimalEnhancement)]
    class Person
    {
     
    }

    [SerializableType]
    class Foo
    {
         [SerializableMember(1)]
         public Person PersonData {get; set; }
    }

Or using code mapping:

    RuntimeTypeModel model = TypeModel.Create();
    model.Add(typeof(Person), true).DefaultFormat = ValueFormat.MinimalEnhancement;

##### The specified mode may be overridden with a member attribute:

    [SerializableType]
    class Foo
    {
         [SerializableMember(5, ValueFormat.Reference)]
         public Person PersonData {get; set; }
    }

Or using code mapping:

    model.Add(typeof(Foo), true)[5]
        .SetSettings(x => x.V.Format = ValueFormat.Reference);

##### For collection members it may be overridden like this:

    [SerializableType]
    class Foo
    {
         [SerializableMember(5)]
         [SerializableMemberNested(/* nested level: */ 1, ValueFormat.Reference)]
         public List<Person> PersonData {get; set; }
    }

Or using code mapping:

    model.Add(typeof(Foo), true)[5]
        .SetSettings(x => x.V.Format = ValueFormat.Reference,
             /* nested level: */ 1);


#### Defaults

When a mode is not specified it's determined automatically:

<table>
<tr><th>Type</th><th>Default mode</th>
<tr><td>class</td><td>Reference</td>
<tr><td>nullable struct/enum</td><td>MinimalEnhancement</td>
<tr><td>struct/enum</td><td>Compact</td>
</table>

#### Legacy attributes

Types mapped with `[ProtoContract]` attributes have special rules applied:
<table>
<tr><th>AsReferenceDefault</th><th>Type</th><th>Mode</th>
<tr><td>true</td><td>any</td><td>Reference</td>
<tr><td>false / not specified</td><td>class</td><td>MinimalEnhancement</td>
<tr><td>false / not specified</td><td>nullable struct/enum</td><td>MinimalEnhancement</td>
<tr><td>false / not specified</td><td>struct/enum</td><td>Compact</td>
</table>


Members mapped with `[ProtoMember]` attributes have special rules applied:
<table>
<tr><th>AsReference</th><th>Type</th><th>Final mode</th>
<tr><td>true</td><td>any</td><td>Reference</td>
<tr><td>false</td><td>any</td><td>From the table above</td>
<tr><td>not specified</td><td>any</td><td>From type settings or (if not specified) from the table above</td>
</table>

For collection members mapped with `[ProtoMember]` item settings are usually copied from the member itself on a stage *before* inherited type settings are applied.