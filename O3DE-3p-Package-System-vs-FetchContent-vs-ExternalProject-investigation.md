(Author, Nick L)

Over the last month or so, I've been using Address Sanitizer to check for various issues in the O3DE codebase.  I've managed to fix each one I've found in at least all of the tests.  The tests in O3DE provide pretty good coverage for the core, less so for the gems.

While doing so, I found very few "False positives" - just about every single time it notified of something, it was a legitimate problem.  Most of the problems were actually in the tests themselves, the test doing something like submitting an object to the engine, the engine taking ownership of the object and deleting, then the test doing something else with that deleted object.  Some of them, however, were legitimate engine issues and have since been fixed.

During this, though a few interesting cases fell out, and one is the case of OpenMesh, as in https://www.graphics.rwth-aachen.de/software/openmesh/

OpenMesh is used privately by the WhiteBox gem, which is a gem that lets you sculpt meshes via moving verts, splitting faces, extruding, and so on, directly in O3DE.  Its an impressive library, but one of the things that most makes it stand out is that its a c++ interface that allows you to deeply customize its internal data structures to use YOUR types.  So for example, you can tell it that the vertices are AZ::Vector3 vertices, and via template magic, that is what happens internally.

The way O3DE uses OpenMesh is via the 3p System, which allows the download of pre-built 3p libraries (so in .so, .lib, .a, binaries already compiled) in a xz (xzip) package.  It is your typical package system, where a file in the root of the package describes it, its license, and so on, and also each package always contains a CMake `FindXXXXX.cmake` file, which allows cmake to just call `find_package(XXXXX)` (so like `find_package(OpenMesh)`) to declare all the dependencies and targets.

These classic 3p packages are created by modifying a build script in https://github.com/o3de/3p-package-source and then triggering a build.  The build machines create and validate the package, and upload it to a non-publi