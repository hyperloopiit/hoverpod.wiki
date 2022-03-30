To build and test the GUI:

# Windows
### VSCode
1. Install a C++ compiler. (MinGW, G++, msvc)
2. Install the C++ extension
3. Install the CMake extension
4. Clone the repo
5. Build and run
### Visual Studio
1. Make sure cmake support is installed
2. Clone the repo
3. Build and run

***

# Linux
* Open terminal and run `sudo apt-get install build-essential libxrandr-dev xorg-dev`
### VSCode
1. Install the C++ extension
2. Install the CMake extension
3. Clone the repo
4. Build and run

***

# MacOS
Probably won't take my time to figure this out for you guys sorry. You need to set OPENGL_INCLUDE path manually, it's deprecated in newer versions of MacOS. You can install a virtual machine, here are the steps I took.
1. Install [UTM](https://mac.getutm.app/)
2. Follow [this guide](https://mac.getutm.app/gallery/ubuntu-20-04) to install Ubuntu on UTM
3. Follow the Linux steps above
