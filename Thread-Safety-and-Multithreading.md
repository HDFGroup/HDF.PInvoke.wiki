Because of the *code-free* nature of HDF.PInvoke, it is as thread-safe as the underlying unmanaged HDF5 library.

**The NuGet packages contain unmanaged DLLs, which were built with thread-safety enabled.**

:warning: Currently, the [binaries distributed by The HDF Group](https://www.hdfgroup.org/HDF5/) are **not** built with thread-safety enabled.

:warning: There are two functions in HDF.PInvoke that are **not** thread-safe: `H5DO.append` and `H5DO.write_chunk`.

It is OK to use unmanaged HDF5 DLLs for single-threaded applications or applications in which only a single thread make calls into the HDF5 library.

### References

* [HDF5 Thread Safe library](https://www.hdfgroup.org/HDF5/doc/TechNotes/ThreadSafeLibrary.html)
* [Thread Safe HDF-5 Issues, and an Implementation Plan](https://gamma.hdfgroup.org/papers/features/mthdf/MTHDFpaper.htm)