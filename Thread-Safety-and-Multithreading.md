Because of the *code-free* nature of HDF.PInvoke, it is as thread-safe as the underlying unmanaged HDF5 library. The NuGet packages contain unmanaged DLLs, which were built with thread-safety enabled. There are two functions which are not thread-safe: `H5DO.append` and `H5DO.write_chunk`.

### References

* [HDF5 Thread Safe library](https://www.hdfgroup.org/HDF5/doc/TechNotes/ThreadSafeLibrary.html)
* [Thread Safe HDF-5 Issues, and an Implementation Plan](https://gamma.hdfgroup.org/papers/features/mthdf/MTHDFpaper.htm)