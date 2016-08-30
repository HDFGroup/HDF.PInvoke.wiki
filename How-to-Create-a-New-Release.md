(Typically, we will update 1.8 and 1.10, but there could be changes which affect only one API.)

1. Make sure [AppVeyor](https://ci.appveyor.com/project/gheber/hdf-pinvoke) is happy!
2. Bump the `AssemblyFileVersion`(s) in [`AssemblyInfo.cs`](https://github.com/HDFGroup/HDF.PInvoke/blob/master/Properties/AssemblyInfo.cs)
3. Update the [NuSpec](https://github.com/HDFGroup/HDF.PInvoke/tree/master/NuGet)(s)
4. Create new [release tag](https://github.com/HDFGroup/HDF.PInvoke/releases)(s)
5. Push the [NuGet packages](https://www.nuget.org/packages/HDF.PInvoke/)
6. Sit back & relax