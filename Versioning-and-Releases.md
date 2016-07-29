## HDF5 Release Version - `MAJOR.MINOR.RELEASE`

The versioning of the HDF5 software is described in this [technical note](https://www.hdfgroup.org/HDF5/doc/TechNotes/Version.html).

HDF5 releases versions are of the form `MAJOR.MINOR.RELEASE`, where `MAJOR` is always 1, and, for the purposes of this discussion, `MINOR` is an even number (8 or 10). The `RELEASE` number changes with the release cycle, currently, about every 6 months. Additionally, an HDF5 version string may include a text suffix such as `-patch1` in `MAJOR.MINOR.RELEASE-patch1`.

## HDF.PInvoke Assembly Version - `MAJOR.MINOR.RELEASE.0`

The HDF.PInvoke assembly version tracks the `MAJOR.MINOR.RELEASE` part of the HDF5 release version, plus a trailing `.0`.
This version number does **not** track possible text suffixes of the HDF5 release version.

## HDF.PInvoke Assembly File Version - `MAJOR.MINOR.RELEASE.BUILD`
