**Depends on *[null support for lists](https://github.com/AqlaSolutions/AqlaSerializer/wiki/V2-plan.-New-binary-format)***

I want to make AqlaSerializer possible to be used as a replacement for BinaryFormatter. 

For this purpose I already added ImplicitFallback property to DefaultAutoAddStrategy so you can set it to automatically add new types as ImplicitFields.

The next step is to make it pass tests for BinaryFormatter which are not related to its specific format.