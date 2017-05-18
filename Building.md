
Compiling the INScore project
======================================================================

The INScore project depends on external libraries:
 - the Qt framework version 5.3 or later (see https://www.qt.io/)
 - the GuidoEngine version 1.60 or greater (see https://github.com/grame-cncm/guidolib)
 - the GuidoAR version 1.00 or greater (see https://github.com/grame-cncm/guidolib)
 - the libmicrohttpd library (see https://www.gnu.org/software/libmicrohttpd/)
 - the oscpack library (included in the INScore repository)
 - optionally: 
     - the MusicXML library  (see https://github.com/grame-cncm/libmusicxml) when you want to support the MusicXMl format.

The present document describes how to compile the INScore project. 
It is organized as follows:

-   [Resolving the required external dependencies](#resolving-the-required-external-dependencies).
-   [Compiling the INScore project](#compiling-inscore).
-   [Resolving the optional external dependencies](#resolving-the-optional-external-dependencies).

----------------------------------------------------------------------
# Resolving the required external dependencies.
----------------------------------------------------------------------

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
You need to compile and install the Guido Engine library prior compiling INScore.
You can get the source code from git:

    > git clone https://github.com/grame-cncm/guidolib.git guidolib
    > cd /your_path_to_the_guido_project/build
    > make linux
    > sudo make -C linux install

You need to compile and install the GuidoAR library prior compiling INScore.
You can get the source code from git:

    > git clone https://github.com/grame-cncm/guidoar.git guidoar
    > cd /your_path_to_the_guidoar_project/build
    > make 
    > sudo make -C linux install

----------------------------------------------------------------------
# Compiling INScore
----------------------------------------------------------------------
The INScore project relies on qmake, a cross-platform, open-source build system provided with Qt.
The build folder contains the project description and is used to generate native projects. 
It contains also a makefile that call qmake to generate the native projects (XCode on MacOS, 
Visual Studio on Windows, Makefiles on linux) and compiles the projects in 'release' mode.
You should resolve the external dependencies prior running make.

It's always possible to switch to native environment and to compile using native IDE instead of 
command line (always usefull in dev phase).

To compile:

    > cd build
    > make

and that's all !!

Note that MusicXML support makes use of dynamic link: it is available when a library with the 
required entry point is found.

**Note for Windows platforms**

The project description is "Visual Studio xxx" oriented. Two scripts are describing the version of 
Visual Studio that you use: 
- `vs-vers` : that gives the full name of your Visual Studio version
- `vs-path` : that gives the full path of your VisualStudio installation
Another script named `qt-arch` gives the architecture of the Qt version that you use. Values should 
be in 'Win32' or 'x64'
These scripts are located in the build folder; You should customize them accordingly.
Note that these scripts are used by the Makefile only. You can skip them if you run qmake manually.
Calling qmake and make requires to have unix like commands installed, which is provided by the
MINGW environment.
However, it should always be possible to compile using QTCreator and the .pro files included 
in the build folder.

**Note for Android platform**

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

**Note for iOS platform**

You need to have one script avaible from the command line:
- `qmake-ios` : create alias to qmake from your Qt iOS distribution somewhere in your PATH environment.

You can compile INScore for iOS with 

    > make ios

Use XCode to deploy the application on your device.

You can also use qtcreator with the INScore.pro project to build and deploy INScore on iOS.

----------------------------------------------------------------------
# Resolving the optional external dependencies
----------------------------------------------------------------------

MusicXML support
----------------------------
You should get the MusicXML library version 2.0 or later from GitHub:
	https://github.com/dfober/libmusicxml
The library is not required to compile the INScore project, nor to run the INScore viewer. 
When the library is not present, MusicXML support is not available.

Faust Compiler support
----------------------------
You should get the branch faust2 of libfaust development branch from git : 

    > git clone git://git.code.sf.net/p/faudiostream/code faudiostream-code

To compile libfaust library do the following:

    > cd faudiostream-code
    > git checkout faust2	
    > make dynamic
    > sudo make install-dynamic


Http server support
----------------------------
You should install libmicrohttpd library (a GNU project) on your computer.
see at https://www.gnu.org/software/libmicrohttpd/ for the different options.
Note that the http server works only on Linux and Mac OS.


 Note about the Guido Font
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
