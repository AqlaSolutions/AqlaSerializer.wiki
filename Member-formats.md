There are two possible formats:

* Compact - plain Google Protocol Buffers format without null support and reference tracking.
* Enhanced - not compatible with `Compact`, reading is compatible between different enhanced write modes:
 * MinimalEnhancement - has null support but still can be applied to non-nullable types.
 * Reference - adds reference tracking, includes MinimalEnhancement.
 * LateReference - indicates that the value should not be traversed recursively, includes Reference.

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

    model.Add(typeof(Foo), true)[5].SetSettings(x => x.V.Format = ValueFormat.Reference);

##### For collection members it may be overridden like this:

    [SerializableType]
    class Foo
    {
         [SerializableMember(5)]
         [SerializableMemberNested(/* nested level: */ 1, ValueFormat.Reference)]
         public List<Person> PersonData {get; set; }
    }

Or using code mapping:

    model.Add(typeof(Foo), true)[5].SetSettings(x => x.V.Format = ValueFormat.Reference, /* nested level: */ 1);


When a mode is not specified it's determined automatically:

<table>
<tr><th>Type</th><th>Default mode</th>
<tr><td>class</td><td>Reference</td>
<tr><td>nullable struct</td><td>MinimalEnhancement</td>
<tr><td>struct</td><td>Compact</td>
</table>

#### Legacy attributes

* Types mapped using `[ProtoContract]` attribute have `DefaultFormat` et to `MinimalEnhancement` or `Compact` automatically unless `AsReferenceDefault` was explicitly set to `true`.
* Members mapped using `[ProtoMember]` attribute with `DynamicType` set to `true` have `Format` set to `MinimalEnhancement` or `Compact` automatically unless `AsReference` was explicitly set to `true`.
* Members of primitive types (string, Uri) mapped using `[ProtoMember]` attribute have `Format` set to `MinimalEnhancement` or `Compact` automatically unless `AsReference` was explicitly set to `true`.


Default for types:
<table>
<tr><th>AsReferenceDefault</th><th>Type</th><<th>Default mode</th>
<tr><td>true</td><td>Any</td><td>Reference</td>
<tr><td>false or not specified</td><td>class</td><td>MinimalEnhancement</td>
<tr><td>false or not specified</td><td>nullable struct</td><td>MinimalEnhancement</td>
<tr><td>false or not specified</td><td>struct</td><td>Compact</td>
</table>


Default for members:
<table>
<tr><th>Reference</th><th>Type</th><th>Default mode</th>
<tr><td>Not specified</td><td>Any</td><td>From type settings</td>
<tr><td>true</td><td>Any</td><td>Reference</td>
<tr><td>false</td><td>nullable struct</td><td>MinimalEnhancement</td>
<tr><td>false</td><td>struct</td><td>Compact</td>


<tr><td>Reference = false (explicitly) for struct</td><td>MinimalEnhancement</td>
<tr><td>DynamicType = true, Reference</td><td>Reference</td>
<tr><td>class</td><td>MinimalEnhancement</td>
<tr><td>nullable struct</td><td>MinimalEnhancement</td>
<tr><td>struct</td><td>Compact</td>
</table>

