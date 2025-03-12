This page is the practical guide for actually doing the work to convert from using a downloaded 3p package to using a built-inline 3p package.

For a full overview of whats involved, see the deep dive at [This wiki page](https://github.com/o3de/o3de/wiki/O3DE-3p-Package-System-vs-FetchContent-vs-ExternalProject-investigation)

## When is it suitable to do this?

Using inline libraries via fetchcontent can bring many benefits (see the above wiki page for pros and cons) but please limit it ones which meet the following criteria
* The are approved by the 3P approval process (TSC, O3DF).  The existing 3p packages are already approved.
* They compile very quickly (This is a difficult metric to follow, but an example for me is taking about 2 hours to compile O3DE, adding 30 seconds on, would not be out of the question).  Header-only libraries automatically meet this criteria since they take 0 seconds to compile.
* They download quickly (Please no repos that contain gigabytes of 'example data')
* They can be compiled using their existing CMake scripts with no (or low amount) of patching in our engine.  If you have to build a whole new build system for them, they belong in pre-built [3P Package system](http://github.com/o3de/3p-package-source).
* They don't need much Platform Abstraction Layer stuff to do completely different things on every platform during compile.
* Nothing in the 3p Package System depends on their binaries.  For example, zlib meets all of the above criteria, but Qt, Python, and several others which don't all depend on it.  So it stays in the 3P Package system so that the compile scripts for the other packages can depend on it, and then the engine can depend on the exact same package.

## When is it mandatory to do this?
* When the library interface does things which make it extremely sensitive to the compiler or linker flags such that they must match absolutely exactly or else bad things happen.  An example is OpenMesh, which lets some STL objects (vector) leak out of its interface in such a way that causes them to be initialized in the library and destroyed in the user of the library.  This causes problems with memory tools like Address Sanitizer and others.

## How?


See [The Whitebox Gem](https://github.com/o3de/o3de/tree/development/Gems/WhiteBox) which uses OpenMesh 3p as an inline compile, for an example of this

The basic folder structure is as such for a 3p called XXXX.

```
+ CMakeLists.txt (cmake root file)
+ 3rdParty (folder)
    + FindXXXX.cmake (file)
    + o3de-XXXX.patch (optional patch file)
    + Installer (folder)
        * FindXXXX.CMake (file)  # this one runs when in a pre-built installer
```

**Everything is case sensitive!  If things depend on your library named `3rdParty::XxXxX` then your Find files must be named `FindXxXxX.cmake` and your targets must be named similarly.**

### The CMakeLists.txt at the root

O3DE Automatically invokes `find_package(XXXX)`, a builtin CMake function, when someone declares a dependency on `3rdParty::XXXX` (it subtracts the 3rdParty bit first).   
CMake automatically searches a list of registered locations (`CMAKE_MODULE_PATH`) for FindXXXX.cmake if someone invokes `find_package(XXXX)`, and executes the file if it is found.  It expects that file to import or declare built targets.   It also expects it to set the variable `XXXX_FOUND`.
The CMake Root file thus just adds the 3rdParty folder to the `CMAKE_MODULE_PATH`, so that the FindXXXX.cmake file will be run if someone declares a dependency on it.

```cmake
list(APPEND CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR}/3rdParty)
set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH})
```

### The FindXXXX.cmake in 3rdParty
This is where most of the action occurs.
When this is invoked, its job is to declare `3rdParty::XXXX` in any way is necessary and then set `XXXX_FOUND`.
CMake doesn't really care how it achieves this - `IMPORTED` libraries, or specifying source code to compile.
See the [OpenMesh FindXXXX.cmake](https://github.com/o3de/o3de/blob/development/Gems/WhiteBox/3rdParty/FindOpenMesh.cmake) for a full example which goes through the process.  You'll have to highly customize this depending on the package.

The above file gives a pretty clear walkthough, but I'll go thru the phases here

#### Phase 0:  Early out if you're already declared
```
if (TARGET 3rdParty::XXXX)
    return()
endif()
```

This is like an include guard but it also lets users substitute their own 3rdParty::XXXX if they want to by getting it in there at a higher level earlier.

#### Phase 1:  FetchContent_Declare
Tell it where to get the source, or the zip file, or whatever.  It works with git repos, zip files, etc.
Always pin it to a specific tag or hash.

If you need to make a patch, or use a patch, use `PATCH_COMMAND cmake -P "${LY_ROOT_FOLDER}/cmake/PatchIfNotAlreadyPatched.cmake" ${OPENMESH_GIT_PATCH}` because CMake tends to try to re-patch already patched things and fail.

Do not use CMAKE_ARGS here, they don't work.  FetchContent does not start a new instance of cmake, so command line arguments are not re-parsed.

#### Phase 2:  FetchContent_MakeAvailable
The command `FetchContent_MakeAvailable` actually fetches the source (via git or unzips a zip etc), and then runs its CMake file as an inline run (similar to `add_subdirectory` or `include()`.  If it doesn't have a cmake file, it does nothing.  You can also give it a bogus CMake directory in `FetchContent_Declare` to make it do nothing on purpose (`SOURCE_SUBDIR bogus`) or you can point it at a custom CMakeLists.txt file you put in 3rdParty using `SOURCE_SUBDIR` to point it there.

Since it is not starting a new instance of CMake to do a subbuld, setting CMAKE_ARGS doesn't do anything.  You must `set()` variables before invoking `FetchContent_MakeAvailable` for them to apply here.  This is why the `openmesh` example does it inside a function - to limit its scope that these variables are set.  You don't have to do that, if the library doesn't allow it - just consider saving global variables and then setting values back after the `FetchContent_MakeAvailable` call returns.

Once `FetchContent_MakeAvailable` returns, the CMakeLists.txt in the downloaded source has run, and it has added any targets it has declared into the O3DE environment.  Those targets will have the same flags as any other O3DE target, such as having debug flags in debug mode, etc. 

Ideally you disable the auto-installation of targets if possible, since we want to carefully control when/how things get installed.  Most 3p libraries have an option to turn off installation.  If all else fails, you can use 

### Phase 3:  Adapt the targets to O3DE
This is your chance to change any compiler settings on the targets from the 3rd Party.

#### Phase 4: Alias the targets for O3DE and finish up
O3DE Expects `3rdParty::XXXX` but the CMake script for the target probably made something like `XXXX` or `SomeCompany::XXXXX` or a series of targets.  O3DE's install system also expects there to be a `XXXX` as well as `3rdParty::XXXX`.

For very simple libraries, this might be as simple as aliasing them to the basic XXXX library generated by the 3p's cmake script:
```
add_library(3rdParty::XXXX ALIAS XXXX)
```

For more complicated ones, you may need to do a bit more work, looping over all their targets, and calling add_library as appropriate.

Avoid calling `ly_create_alias` unless you're confident.  
`ly_create_alias(NAMESPACE 3rdParty NAME XXXX TARGETS XXXX) This function does 3 things
1. creates an alias called `XXXX`.  This will fail if XXXX already is declared by the 3p library.
2. creates an alias called `3rdParty::XXXX`
3. Registers `3rdParty::XXXX` with the installer autogeneration system that will generate fake import targets for you.

1 might fail
3 Is probably not desired.  It *might* work, since the autogeneration looks at what include files and lib files which are generated, and if it does, in your testing, you don't need to make the 3rdParty/Installer/FetchContent.   

once this is done though, you can invoke
`set(XXXX_FOUND TRUE PARENT_SCOPE)` in the script to signal success.  if you're not inside a scoped function, remove the `PARENT_SCOPE`





