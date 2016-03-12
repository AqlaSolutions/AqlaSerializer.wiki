### Member Settings

Each member settings are determined from multiple layers, each layer overrides values specified in previous layers. Some layers can only be specified from code by using `RuntimeTypeModel`. In examples I will use the `ValueFormat` setting which is described in details <a href="https://github.com/AqlaSolutions/AqlaSerializer/wiki/Member-Formats">here</a>.

#### Declared type

Can be specified with attribute:

    [SerializableType(ValueFormat.Reference)]
    public class Foo
    {
    
    }

Or from a code:

    RuntimeTypeModel model = TypeModel.Create();
    var tm = model.Add(typeof(Foo), true); // may already exist, it's ok
    tm.DefaultFormat = ValueFormat.Reference;

#### Type override

Overrides a type settings on model-level:

    RuntimeTypeModel model = TypeModel.Create();
    // all types will have Compact format
    model.AddTypeOverride(type => type.DefaultFormat = ValueFormat.Compact);

Overrides are called before finalizing type settings which happens when a type is first used for building a member serializer or root serializer is being built.

#### Member itself

Can be specified with attribute:

    [SerializableMember(5, ValueFormat.Compact)]
    public Foo FooMember { get; set; }

Or from a code:

    RuntimeTypeModel model = TypeModel.Create();
    var tm = model.Add(typeof(Foo), true); // may already exist, it's ok
    tm[5].SetSettings(x => x.V.Format = ValueFormat);


#### Member override

Overrides a member settings on model-level:

    RuntimeTypeModel model = TypeModel.Create();
    // all types will have Compact format
    model.AddFieldOverride(type => type.SetSettings(x => x.V.Format = ValueFormat.Compact);

Overrides are called before finalizing member settings which happens when a container type serializer is being built.

### Member nested levels

Collection members have nested levels e.g.

    public List<Bar>[] Bars { get; set; }

has levels:

<table>
<tr><th>Level</th><th>Type</th><th>Serializer</th>
<tr><td>0</td><td>List&lt;Bar&gt;[]</td><td>Array</td>
<tr><td>1</td><td>List&lt;Bar&gt;</td><td>List</td>
<tr><td>2</td><td>Bar</td><td>Type</td>
</table>

Each level separately uses the same pipeline as described above. 

E.g. level 2 will use settings of type `Bar` overridden by specified settings on the member:

    [SerializableMember(5)]
    [SerializableMemberNested(2, ValueFormat.Compact)] // serialize Bar as compact
    public List<Bar>[] Bars { get; set; }

Each level can be specified from a code:

    tm[5].SetSettings(x => x.V.Format = ValueFormat, /* nested level: */ 2);

##### Nested levels for root type

If you want to serialize collection as a root object like

    model.Serialize(ms, new List<Bar>());

the settings specified for `Bar` type will be used for nested level 1. If you want to override them only for `List<Bar>` case you can do it from code like:

    model.Add(typeof(List<Bar>), true).SetNestedSettingsWhenRoot(x => x.V.Format = ValueFormat.Compact, 1);