Here we will discuss how to export classes/functions from shared library (Karma engine library) so that they may be used by the application.

Widows
------
On Windows platform, [DLLs](https://en.wikipedia.org/wiki/Dynamic-link_library) are used for dynamically linking shared libraries. The idea is to use ``` __declspec(dllexport) ``` keyword which informs the compiler to set the following class/function for export. This essentially creates ``` .lib ``` file containing the information related to exported elements.

Generally macros like ``` LIBRARYNAME_API ``` are used to export the elements. In Karma we define ``` KARMA_API ``` as follows ([Karma code](https://github.com/ravimohan1991/KarmaEngine/commit/faf91175ebed5c66e17307ac71c80f6fa78461b8#diff-d202db09e4074e46c7a9a8cb8e4ee7152152a5ac59ac9625414fcbaaf1962770))
```C++
#ifdef KR_WINDOWS_PLATFORM
	#ifdef KR_BUILD_DLL
		#define KARMA_API __declspec(dllexport)
	#else
		#define KARMA_API __declspec(dllimport)
	#endif
#else
	#error Supports Windows only!
#endif
```

Then we can define a class (or function) in the following manner ([Karma code](https://github.com/ravimohan1991/KarmaEngine/commit/faf91175ebed5c66e17307ac71c80f6fa78461b8#diff-dbad908d5533ed4375453d1d9080767667f947f0e6114c7ec256bca76a261264))
```C++
class KARMA_API Application
{
public:
	Application();
	~Application();

	void Run();
};
```

Now the class ``` Application ``` can be imported by another program (outside of DLL), by including relevant header, as shown [here](https://github.com/ravimohan1991/KarmaEngine/commit/faf91175ebed5c66e17307ac71c80f6fa78461b8#diff-9e4bceca286d5b977975f08ebd809c511e512d5e98b8edc9f9faca7fe76f9b13).

Linux
-----
For Linux we have shared object (.so) files which are analogous to DLLs. We modify the code to make ``` KARMA_API ``` accessible in Linux as follows
```C++
#ifdef KR_WINDOWS_PLATFORM
	#ifdef KR_BUILD_DLL
		#define KARMA_API __declspec(dllexport)
	#else
		#define KARMA_API __declspec(dllimport)
	#endif
#elif defined KR_LINUX_PLATFORM
    #ifdef KR_BUILD_SO
        #define KARMA_API __attribute__((visibility("default")))
    #else
        #define KARMA_API
    #endif
#else
#error Unsupported Platform detected!
#endif
```
Make sure to define macros ```KR_LINUX_PLATFORM``` and ```KR_BUILD_SO``` for the projects appropriately. Premake can be used for this purposed (see [here](https://github.com/ravimohan1991/KarmaEngine/commit/cfadad34b94c4c6154fee51ff16f514d3c2b511e#diff-305eff9084f83e9096ab2d18b9815c7b52c4d3603363d3d6a27e1c85f466ec45)).

Also we have added ``` linkoptions { '-Wl,-rpath=\\$$ORIGIN' }``` [here](https://github.com/ravimohan1991/KarmaEngine/commit/cfadad34b94c4c6154fee51ff16f514d3c2b511e#diff-305eff9084f83e9096ab2d18b9815c7b52c4d3603363d3d6a27e1c85f466ec45) so that the Application may look for the ```.so``` file in the same directory.

--------------------------------------------------------------------------------------------------------------

This entire issue is smoothly handled by CMake in a development platform invariant way by setting the variable like so
```
option(BUILD_SHARED_LIBS "Build shared libraries" ON)
``` 

However Windows seems defiant enough and it seems that extra 
```
set(CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS ON)
```
is needed to do the work of ```__declspec(dllexport)``` for exporting symbols.