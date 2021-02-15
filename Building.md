
Compiling the INScore project
======================================================================

## Prerequisites

 - you must have [Qt](https://www.qt.io/) version 5.11 or later installed
 - you must have [cmake](https://cmake.org) version 3.6.0 or greater installed.
 - you must have [libmicrohttpd](https://www.gnu.org/software/libmicrohttpd/) installed.

The present document describes how to compile the INScore project. 

<!-- 
It is organized as follows:

-   [Compiling the INScore project](#compiling-inscore).
-   [Resolving the optional external dependencies](#resolving-the-optional-external-dependencies).
-   [Platform dependent notes](#platform-dependent-notes).
 -->

<!-- 
# Resolving the required external dependencies.

#### All platform
----------------------------
You should first install Qt version 5.3 or greater.
Installation depends on your platform. See at https://www.qt.io/

#### Mac OS
----------------------------
The GuidoEngine library is included in binary form in the `lib/GuidoEngine/macosx` folder.
The GuidoAR library is included in binary form in the `lib/GuidoAR/macosx` folders.

#### Windows
----------------------------
The GuidoEngine library is included in binary form in the `lib/GuidoEngine/win32` and `win64` folders.
The GuidoAR library is included in binary form in the `lib/GuidoAR/win32` and `win64` folders.
The binaries have been compiled with Visual C++ Version 12.
You should check your environment compatibility and notably for the potential runtime issues.
libmicrohttpd is (not yet) required for windows (yet unsupported httpd object) 

#### Linux
----------------------------
In addition to the Qt Framework, you need to install the `qtgstreamer-plugins-qt5` to support video objects.

You need to compile and install the Guido Engine library prior compiling INScore.
You can get the source code from git:

    > git clone https://github.com/grame-cncm/guidolib.git guidolib
    > cd /your_path_to_the_guido_project/build
    > make 
    > sudo make install

You need to compile and install the GuidoAR library prior compiling INScore.
You can get the source code from git:

    > git clone https://github.com/grame-cncm/guidoar.git guidoar
    > cd /your_path_to_the_guidoar_project/build
    > make 
    > sudo make -C linux install

### Http server
----------------------------
You should install `libmicrohttpd` library (a GNU project) on your computer.
see at https://www.gnu.org/software/libmicrohttpd/ for the different options.
Note that the http server is supported only on Linux and Mac OS.
 -->

----------------------------------------------------------------------
## Compiling

The INScore build system relies on 'make' and [cmake](https://cmake.org)
The 'build' folder contains a 'Makefile' that call 'cmake' to generate the native projects and to compile in 'release' mode.

To compile:
~~~~~~~~~~
    > cd build
    > make
~~~~~~~~~~

and that's all !!

Want to get more control over the build process?
~~~~~~~~~~
    > make help
~~~~~~~~~~

Of course, if you are comfortable with 'cmake', you can always directly call 'cmake' commands.

### Warning
Don't run the 'cmake' commands from the 'build' folder, it'll overwrite the Makefile. In case you do so, you can restore the Makefile using
~~~~~~~~~~
    > git checkout Makefile
~~~~~~~~~~


### Note for Windows
On Windows, a specific script named 'Make.bat' provides services roughly equivalent to the 'Makefile'. Just replace 'make' with 'make.bat' on the above instructions.

### INScore external modules

The INScore project depends on external libraries:
 - the [GuidoEngine](https://github.com/grame-cncm/guidolib) library: included as submodule
 - the [GuidoAR](https://github.com/grame-cncm/guidoar) library: included as submodule
 - the [MusicXML](https://github.com/grame-cncm/libmusicxml) library: included as submodule
 - the [oscpack](https://github.com/RossBencina/oscpack) library (included in the INScore repository)

Note that MusicXML support makes use of dynamic link: it is available only when a library with the 
required entry point is found.



<!-- 
### Note for Android
----------------------------
You need to have Qt for android and the Android SDK and NDK installed on your computer.
The three following environnement variables must be defined:
ANDROID_NDK_ROOT = root path of android NDK
ANDROID_SDK_ROOT = root path of android SDK
ANDROID_HOME = root path of android SDK

You need to have two scripts avaible from the command line:
- `qmake-android` : create alias to qmake from your Qt android distribution somewhere in your PATH environment.
- `androiddeployqt`: available from your Qt android distribution but not in the PATH by default

To compile:
	change to 'build' directory

    > cd build
    > make android [KEYSTOREPATH=XXX CERTIFICATEALIAS=YYY]

The two variables `KEYSTOREPATH` and `CERTIFICATEALIAS` are optional but required to sign the android application.
- `KEYSTOREPATH`  is the path of your keystorefile.
- `CERTIFICATEALIAS` is the alias of the certificate.

To install application on your device use :

    > make androidInstall

You can also use qtcreator with the INScore.pro project to build and deploy INScore on android.
 -->

<!-- 
### Note for iOS
----------------------------
You need to have one script avaible from the command line:
- `qmake-ios` : create alias to qmake from your Qt iOS distribution somewhere in your PATH environment.

To compile:
	change to 'build' directory

    > cd build
    > make ios

Use XCode to deploy the application on your device.

You can also use qtcreator with the INScore.pro project to build and deploy INScore on iOS.
 -->


### Note about the Guido Font
----------------------------
INScore is distributed as a standalone application and should work as is. 
However, depending on your platform and on your operating system version, it may fail to load 
the music font correctly. The symptom is strange glyphs when you display symbolic music notation.
To solve the problem, you have to install the font manually:

 - the music font file is `guido2.ttf`, it is located along the application
 - to install double click the `guido2.ttf` file. On most of the systems, a font manager will open that contains an install button.

Note also that to update an existing font file, it is safer to uninstall the previous version before installing the new one.

----------------------------
In case of trouble, contact me: <fober@grame.fr>
