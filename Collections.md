### Available formats

See <a href="https://github.com/AqlaSolutions/AqlaSerializer/wiki/Collection-formats">the dedicated wiki page</a>.

### Collection handling

Collection types use a special handling and can't have serializable members. You may want your type to be handled not as a collection:

    [SerializableType(IgnoreListHandling = true)]
    class NotACollection : IList<int>
    {
        // ...
    }

Or the same using code mapping:

    RuntimeTypeModel model = TypeModel.Create();
    model.Add(typeof(NotACollection), true).IgnoreListHandling = true;


### Auxiliary mode

For <i>not</i> nested collections without a contract attribute (SerializableType, DataContract, etc) the Auxiliary mode is used unless a collection type is explicitly registered with `model.Add`. You can disable this behavior by specifying `model.AlwaysUseTypeRegistrationForCollections = true`.

The purpose of this mode is to allow serialization for unknown collection types when an item type is registered. It may be useful for precompiled models where adding a new collection type is not possible.

Auxiliary mode always uses `GoogleNotPacked` format.
