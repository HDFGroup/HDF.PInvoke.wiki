Strings appear in HDF5 in the following places:

1. Link names (HDF5 path names)
2. Attribute names
3. File names
4. Field names of compound datatypes
5. String constants in enumerated datatypes
6. Tags of opaque datatypes
7. Comments (*Deprecated!*)
8. Attribute or dataset elements

Every string in HDF5 is represented as a byte sequence plus an explicit piece of metadata (encoding) or *a priori* knowledge. Currently, HDF5 supports two character encodings, *ASCII* (default) and *UTF-8*.

The character encoding of items 1, 2 is stored in their creation properties.

The character encoding of 3 to 7 is limited to ASCII and NOT stored explicitly.

The character encoding of 8 is stored in the attribute's or dataset's datatype.

In the C-API, strings are represented as ``char*`` pointers. Counterparts on the .NET side include ``byte[]`` and ``string`` (``StringBuilder``). .NET ``string`` strings are UTF-16 encoded Unicode strings. PInvoke supports declarative string marshaling for ASCII and Unicode (UTF-16) strings.

In HDF.PInvoke, we have to strike a balance between the convenience of ``string`` strings, and HDF5's default ASCII encoding on one hand, and PInvoke's lack of support for marshaling UTF-8 encoded strings.