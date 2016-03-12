### Member Settings

Assume a serializable type have a property:

    public Foo FooMember { get; set; }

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
    tm.DefaultValueFormat = ValueFormat.Reference;

#### Member itself

Can be specified with attribute:

    [SerializableMember(1, ValueFormat.Compact)]
    public Foo FooMember { get; set; }

Or from code:

    RuntimeTypeModel model = TypeModel.Create();
    var tm = model.Add(typeof(Foo), true); // may already exist, it's ok
    tm[1].SetSettings(x => x.V.ValueFormat = ValueFormat);

### Override

Can be specified only from code:

    RuntimeTypeModel model = TypeModel.Create();
    model.Override(

#### Member nested levels

