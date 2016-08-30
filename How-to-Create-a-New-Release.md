(Typically, we will update 1.8 and 1.10, but there could be changes which affect only one API.)

1. Make sure [AppVeyor](https://ci.appveyor.com/project/gheber/hdf-pinvoke) is happy!
2. Bump the `AssemblyFileVersion`(s) in [`AssemblyInfo.cs`](https://github.com/HDFGroup/HDF.PInvoke/blob/master/Properties/AssemblyInfo.cs)
3. Update the [NuSpec](https://github.com/HDFGroup/HDF.PInvoke/tree/master/NuGet)(s)
4. Push the [NuGet package](https://www.nuget.org/packages/HDF.PInvoke/)(s)
5. Verify the [NuGet package](https://www.nuget.org/packages/HDF.PInvoke/)(s)
6. Update [`README.md`](https://github.com/HDFGroup/HDF.PInvoke/blob/master/README.md)
7. Create a pull request.
8. Create new [release tag](https://github.com/HDFGroup/HDF.PInvoke/releases)(s)
9. Sit back & relax