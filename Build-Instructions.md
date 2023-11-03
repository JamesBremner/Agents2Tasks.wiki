Building the Agents2Tasks application from source code requires considerable experience with installing and running windows tool chains. Here are the high level steps:

- Create a folder to hold the source code

- Download source code from this github repository. Use the option "Open in GitHub desktop" 

- Download the raven::set software engineering toolset source code from github repository https://github.com/JamesBremner/raven-set

- Download the Pathfinder graph theory library from https://github.com/JamesBremner/PathFinder

- Download the windex wrapper for the windows API from https://github.com/JamesBremner/windex

- Download and install the latest g++ 64 bit compiler from http://www.msys2.org/ Follow installation instructions on that page. Note that you will have to stop and restart the MSYS2 command line tool several times. To do this, close the window and then run C:\msys64\msys2_shell. When pacman ( packet manager ) reports "there is nothing to do" run it once more with the command pacman -S mingw-w64-x86_64-toolchain Ensure the compiler is in the path.

