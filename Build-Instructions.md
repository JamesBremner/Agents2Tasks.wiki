Building the Agents2Tasks application from source code requires considerable experience with installing and running windows tool chains. Here are the high level steps:

- Create a folder to hold the source code

- Download source code from this github repository. Use the option "Open in GitHub desktop" 

- Download the raven::set software engineering toolset source code from github repository https://github.com/JamesBremner/raven-set

- Download the Pathfinder graph theory library from https://github.com/JamesBremner/PathFinder

- Download the windex wrapper for the windows API from https://github.com/JamesBremner/windex

- Download and install the latest g++ 64 bit compiler from http://www.msys2.org/ Follow installation instructions on that page. Note that you will have to stop and restart the MSYS2 command line tool several times. To do this, close the window and then run C:\msys64\msys2_shell. When pacman ( packet manager ) reports "there is nothing to do" run it once more with the command pacman -S mingw-w64-x86_64-toolchain 

- Ensure the compiler is in the path.
```
C:\Users\James>g++ -v
Using built-in specs.
COLLECT_GCC=g++
COLLECT_LTO_WRAPPER=C:/Users/James/code_ext/msys64/mingw64/bin/../lib/gcc/x86_64-w64-mingw32/11.2.0/lto-wrapper.exe
Target: x86_64-w64-mingw32
Configured with: ../gcc-11.2.0/configure --prefix=/mingw64 --with-local-prefix=/mingw64/local --build=x86_64-w64-mingw32 --host=x86_64-w64-mingw32 --target=x86_64-w64-mingw32 --with-native-system-header-dir=/mingw64/x86_64-w64-mingw32/include --libexecdir=/mingw64/lib --enable-bootstrap --enable-checking=release --with-arch=x86-64 --with-tune=generic --enable-languages=c,lto,c++,fortran,ada,objc,obj-c++,jit --enable-shared --enable-static --enable-libatomic --enable-threads=posix --enable-graphite --enable-fully-dynamic-string --enable-libstdcxx-filesystem-ts --enable-libstdcxx-time --disable-libstdcxx-pch --disable-libstdcxx-debug --enable-lto --enable-libgomp --disable-multilib --disable-rpath --disable-win32-registry --disable-nls --disable-werror --disable-symvers --with-libiconv --with-system-zlib --with-gmp=/mingw64 --with-mpfr=/mingw64 --with-mpc=/mingw64 --with-isl=/mingw64 --with-pkgversion='Rev2, Built by MSYS2 project' --with-bugurl=https://github.com/msys2/MINGW-packages/issues --with-gnu-as --with-gnu-ld --with-boot-ldflags='-pipe -Wl,--dynamicbase,--high-entropy-va,--nxcompat,--default-image-base-high -Wl,--disable-dynamicbase -static-libstdc++ -static-libgcc' 'LDFLAGS_FOR_TARGET=-pipe -Wl,--dynamicbase,--high-entropy-va,--nxcompat,--default-image-base-high' --enable-linker-plugin-flags='LDFLAGS=-static-libstdc++\ -static-libgcc\ -pipe\ -Wl,--dynamicbase,--high-entropy-va,--nxcompat,--default-image-base-high\ -Wl,--stack,12582912'
Thread model: posix
Supported LTO compression algorithms: zlib zstd
gcc version 11.2.0 (Rev2, Built by MSYS2 project)
```

- Optional: Download and install VSCODE from https://code.visualstudio.com/download  This is recomended, but not essential. Open the folder where you installed this repo and the VSCODE project will be automatically loaded.

- Optional: Instead of using VSCODE you can run the makefile directly with this command

`Agents2Tasks>mingw32-make -f .vscode/makefile starter`

- Whichever method used, the build log should look like this

mingw32-make.exe -f .vscode/makefile starter 

```
g++  -std=c++17 -g -D_mingw_ \
-c -o .vscode/obj/main.o ./src/main.cpp -I./include -I../windex/include -I../raven-set -I../../code_ext/boost/boost1_78
g++  -std=c++17 -g -D_mingw_ \
-c -o .vscode/obj/cGUI.o ./src/cGUI.cpp -I./include -I../windex/include -I../raven-set -I../../code_ext/boost/boost1_78
g++  -std=c++17 -g -D_mingw_ \
-c -o .vscode/obj/allocator.o ./src/allocator.cpp -I./include -I../windex/include -I../raven-set -I../../code_ext/boost/boost1_78
g++  -std=c++17 -g -D_mingw_ \
-c -o .vscode/obj/cGraph.o ../PathFinder/src/cGraph.cpp -I./include -I../windex/include -I../raven-set -I../../code_ext/boost/boost1_78
g++  -std=c++17 -g -D_mingw_ \
-c -o .vscode/obj/GraphTheory.o ../PathFinder/src/GraphTheory.cpp -I./include -I../windex/include -I../raven-set -I../../code_ext/boost/boost1_78
g++ -g \
-o bin/starter.exe .vscode/obj/main.o .vscode/obj/cGUI.o .vscode/obj/allocator.o .vscode/obj/cGraph.o .vscode/obj/GraphTheory.o  \
-static-libstdc++ -static-libgcc -static -lComctl32 -lgdiplus -lgdi32 -lcomdlg32 -lstdc++fs -L../../code_ext/boost/boost1_78/lib -lboost_system-mgw11-mt-x64-1_78 -lboost_program_options-mgw11-mt-x64-1_78
```
