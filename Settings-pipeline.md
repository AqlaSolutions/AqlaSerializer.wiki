### Member Settings

Each member settings are determined from multiple layers, each layer overrides values specified in previous layers. Some layers can only be specified from code by using `RuntimeTypeModel`. In examples I will use the `ValueFormat` setting which is described in details <a href="https://github.com/AqlaSolutions/AqlaSerializer/wiki/Member-Formats">here</a>.

#### Declared type

Can be specified with attribute:

    [SerializableType(ValueFormat.Reference)]
    public class Foo
    {
    
    }

Or from code:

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

Or from code:

    RuntimeTypeModel model = TypeModel.Create();
    var tm = model.Add(typeof(Foo), true); // may already exist, it's ok
    tm[5].SetSettings(x => x.V.ValueFormat = ValueFormat);


#### Member override

Overrides a member settings on model-level:

    RuntimeTypeModel model = TypeModel.Create();
    // all types will have Compact format
    model.AddFieldOverride(type => type.SetSettings(x => x.V.Format = ValueFormat.Compact);

Overrides are called before finalizing member settings which happens when a container type serializer is being built.

#### Member nested levels

