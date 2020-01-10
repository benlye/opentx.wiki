# Preparing the Build Environment

To build OpenTX on Windows you will need Visual Studio installed and a number of other tools installed.  

These instructions assume that you are starting from a clean slate, with nothing installed.  If you already have one of the build environment tools installed you may need to adapt the instructions accordingly.

## 1. Install Visual Studio 2019, Community Edition
https://visualstudio.microsoft.com/downloads/
* Select "Custom" installation, under "Programming languages" select "Visual C++"
* You can de-select "Microsoft Foundation Classes for C++" in the child elements to save about 2GB of disk space.

## 2. Install Qt, including the Visual Studio tools and MinGW
1. Download the Qt Online Installer from https://www.qt.io/download-qt-installer
1. De-select all components
1. Expand the latest version (the top item) and select **MSVC 2017 32-bit**
1. Expand Developer and Designer Tools and select **MinGW 7.3.0 32-bit**
1. Click **Next** to install the selected tools

When the installation is finished, add these folders to the system PATH:
* `C:\Qt\Tools\mingw730_32\bin`
* `C:\Qt\Tools\QtCreator\bin`

## 3. Install CMAKE
https://cmake.org/download/
* Choose the latest Windows x64 or x86 installer as appropriate for your system
* During the installation check the option to **Add cmake to the path for all users**

## 4. Install the latest Python 2.7 x86 Release
https://www.python.org/downloads/windows/
* Install for all users
* Add python.exe to the path

## 5. Install PIP
https://www.liquidweb.com/kb/install-pip-windows/

## 6. Install Python packages with PIP
* `pip install pillow`
* `pip install clang`

## 7. Install PyQt4 (32-bit)
https://sourceforge.net/projects/pyqt/files/PyQt4/PyQt-4.11.4/PyQt4-4.11.4-gpl-Py2.7-Qt4.8.7-x32.exe/download
* Newer PyQt4 releases do not include an installer.  The last version with an installer was PyQt4-4.11.4.
* When the installation finishes remove `C:\python27\Lib\site-packages\PyQt4` from the system PATH

## 8. Install PThreads
ftp://sourceware.org/pub/pthreads-win32/pthreads-w32-2-8-0-release.exe
* Extract to C:\Programs\pthreads

## 9. Install GCC for ARM
https://launchpad.net/gcc-arm-embedded/4.7/4.7-2013-q3-update/+download/gcc-arm-none-eabi-4_7-2013q3-20130916-win32.exe
* Select "Add path to environment variable"

## 10. Install LibSDL
http://www.libsdl.org/download-1.2.php
1. Download the Win32 Visual C++ Development Libraries
1. Unzip SDL-x.x.xx-win32.zip to "C:\Programs\SDL" (x.x.xx represents version number, get the latest)
1. Copy the files from `lib\x86` to `lib`
