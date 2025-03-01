(Author, Nick L)

Over the last month or so, I've been using Address Sanitizer to check for various issues in the O3DE codebase.  I've managed to fix each one I've found in at least all of the tests.  The tests in O3DE provide pretty good coverage for the core, less so for the gems.

While doing so, I found very few "False positives" - just about every single time it notified of something, it was a legitimate problem.  Most of the problems were actually in the tests themselves, the test doing something like submitting an object to the engine, the engine taking ownership of the object and deleting, then the test doing something else with that deleted object.  Some of them, however, were legitimate engine issues and have since been fixed.

Before going futher, here's a really brief rundown of the three options for 3p

## Open 3D Engine's 3p system

These classic 3p packages are created by modifying a build script in https://github.com/o3de/3p-package-source and then triggering a build using build automation (github actions). 

The build scripts are pull-requestable, and each package consist of a script that, for each supported platform:
* Fetches the original source code from the original author's site (so clones their github, or whatever)
* OPTIONALLY, patches it in some way to make it work better with O3DE.
* Executes a set of build commands, usually just a cmake configure + build - usually twice - building in debug, and release.
* Copies artifacts from the build to an install image folder (include files, lib files, license files...)
* Generates a `FindXXXXX.cmake` file that declares the targets, where the include files are, what static libraries, etc.

The script can also be run by a user to locally build an test the package.

The build machine zips up the install image folder, then validates the package, and uploads the zip to a non-public CDN (These steps are gated by maintainer scrutiny to avoid malicious intent).   

The O3DE repo that uses the packages can then have a pull request made that pulls the new package, since the O3DE build machines have access to the private CDN even if the public doesn't.  Once that passes AR and maintainer scrutinty, maintainers can then opt to deploy the new package to the public CDN, and the pull request to update O3DE to pull the new package can be merged.

It is quite a disconnected set of operations but it works especially well for really large binaries that take forever to compile.  

The way O3DE uses these packages is that when it realizes it needs a package, it downloads it, verifies the hash, then unzips them to a folder (`%USERPROFILE%/.o3de/3rdParty/packages` by default) and then adds the root of the unzipped package to the global path that CMake uses to 'find' packages when `find_package(xxx)` is invoked.  From there on, its pure normal CMake that kicks in.  If something in CMake calls `find_package(Blah)`, CMake will search all those folders for `FindBlah.cmake` and if it finds it, it will run it, which then declares all the libraries and stuff.  

## FetchContent

FetchContent is another 

During this, though a few interesting cases fell out, and one is the case of OpenMesh, as in https://www.graphics.rwth-aachen.de/software/openmesh/

OpenMesh is used privately by the WhiteBox gem, which is a gem that lets you sculpt meshes via moving verts, splitting faces, extruding, and so on, directly in O3DE.  Its an impressive library, but one of the things that most makes it stand out is that its a c++ interface that allows you to deeply customize its internal data structures to use YOUR types.  So for example, you can tell it that the vertices are AZ::Vector3 vertices, and via template magic, that is what happens internally.

The way O3DE uses OpenMesh is via the 3p System, which allows the download of pre-built 3p libraries (so in .so, .lib, .a, binaries already compiled) in a xz (xzip) package.  It is your typical package system, where a file in the root of the package describes it, its license, and so on, and also each package always contains a CMake `FindXXXXX.cmake` file, which allows cmake to just call `find_package(XXXXX)` (so like `find_package(OpenMesh)`) to declare all the dependencies and targets.

OpenMesh is interesting here in that its nature (you can use your