Because of the *code-free* nature of HDF.PInvoke, it is as thread-safe as the underlying unmanaged HDF5 library.

**The NuGet packages contain unmanaged DLLs, which were built with [thread-safety enabled](https://www.hdfgroup.org/hdf5-quest.html#tsafe).**

:warning: Currently, the [binaries distributed on The HDF Group website](https://www.hdfgroup.org/HDF5/) are **not** built with thread-safety enabled.

:warning: There are two functions in HDF.PInvoke, `H5DO.append` and `H5DO.write_chunk`, that are thread-safe but **not atomic**. This may lead to unexpected (erroneous) application behavior when invoked by two or more threads simultaneously.

It is OK to use unmanaged HDF5 DLLs for single-threaded applications or applications in which only a single thread make calls into the HDF5 library.

### References

* [HDF5 Thread Safe library](https://www.hdfgroup.org/HDF5/doc/TechNotes/ThreadSafeLibrary.html)
* [Thread Safe HDF-5 Issues, and an Implementation Plan](https://gamma.hdfgroup.org/papers/features/mthdf/MTHDFpaper.htm)