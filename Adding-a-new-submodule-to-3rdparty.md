# Prepare directory and use git to init your dependency

**For the tutorial requirements a `test` will be a submodule name.**

First of all you have to do is create a new directory where the submodule will be initialized to.
So switch to `3rdparty` directory and create one, eg. `test`. Having done it, switch yourself in git to main directory of project and type `git submodule add *git-repository* 3rdparty/test` where test is your already new created directory. If you wanted to clone on specific tag, you have to fork on that tag a desired submodule project and provide repository URL from your account. URL may be absolute or relative.

# Filling CMake with appropriate configuration

## 3rdparty/CMakeLists.txt ##

At the beginning switch to `3rdparty/CMakeLists.txt`. Find a section where all `update_git_submodule` are and
update your submodule as well - type update_git_submodule(./test). Remember, `test` is a name of directory created in section above.

In next step we will be adding a directory to CMake project. Choose appropriate place where you will type `#test` to make it easier to read. Bellow it you will be setting basic CMake variables overriding library settings to pass them to the submodule before adding it as directory to the main project. To do it, type

```
set(_OLD_BUILD_SHARED_LIBS ${BUILD_SHARED_LIBS})
set(_OLD_BUILD_STATIC_LIBS ${BUILD_STATIC_LIBS})
set(_OLD_BUILD_TESTING ${BUILD_TESTING})
set(BUILD_SHARED_LIBS OFF)
set(BUILD_STATIC_LIBS OFF)
set(BUILD_TESTING OFF)
```

`set` documentation is here https://cmake.org/cmake/help/v3.3/command/set.html

The reason for that is we have to pass those variables to the new submodule's CMake, but we have to consider it could override those, so we save them to `_OLD_BUILD_xxx`.

Look at the openEXR submodule for a while. You may see something similar to

```
set(PYILMBASE_ENABLE OFF CACHE STRING "" FORCE)
set(OPENEXR_BUILD_UTILS OFF CACHE STRING "" FORCE)
set(OPENEXR_VIEWERS_ENABLE OFF CACHE STRING "" FORCE)
```

What it does is ensuring those variables provided by OpenEXR submodule will be unset. Pay attention that
we are forcing it, and furthermore those variables aren't treated as local variables. So if you were to
unset some variables provided by another submodule, `test` though - you have to deal with them like mentioned.

https://cmake.org/cmake/help/v3.0/command/set.html in `* Variable types in CMake *`

Having done it, add your directory `add_subdirectory(test test EXCLUDE_FROM_ALL)`
If you don't know what it does, look at https://cmake.org/cmake/help/v3.0/command/add_subdirectory.html

The next step is to just recoup `BUILD_xxx` variables, so type

```
set(BUILD_SHARED_LIBS ${_OLD_BUILD_SHARED_LIBS})
set(BUILD_STATIC_LIBS ${_OLD_BUILD_STATIC_LIBS})
set(BUILD_TESTING ${_OLD_BUILD_TESTING})
```

## source/Irrlicht/CMakeLists.txt ##

TODO