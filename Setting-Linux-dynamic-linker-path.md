**Definition**: Dynamic linker is a Linux program which finds and loads the shared objects (shared libraries) needed by a program, prepare the program to run, and then run it. Linux binaries require dynamic linking (linking at run time) unless the ```-static``` option was given to ld(1) during compilation.

The dynamic linker runs implicitly when running a Linux binary. On the other hand, it can be run explicitly in the terminal 
```bash
 /lib/ld-linux.so.*  [OPTIONS] [PROGRAM [ARGUMENTS]]
```
When resolving library dependencies, the dynamic linker first inspects each dependency string to see if it contains a slash (this can occur if a library pathname containing slashes was specified at link time). If a slash is found, then the dependency string is interpreted as a (relative or absolute) pathname, and the library is loaded using that pathname. 

More information can be found [here](https://linux.die.net/man/8/ld-linux).

I shall focus on the Linux environment variable ```LD_LIBRARY_PATH```. It is a a colon-separated set of directories where (shared in our case) libraries should be searched for first, before the standard set of directories; this is useful when debugging a new library or using a nonstandard library for special purposes.

More generally ```LD_LIBRARY_PATH``` looks for the [ELF](https://github.com/ravimohan1991/KarmaEngine/wiki/Executable-and-Linkable-Format) libraries.