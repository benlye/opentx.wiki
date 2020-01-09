# Preparing the Build Environment

To build OpenTX on Windows you will need Visual Studio installed.  If you do not already have a copy you can install the Community edition for free.  If you already have Visual Studio installed you can skip this step.

1. Install Visual Studio 2019, Community Edition
   https://visualstudio.microsoft.com/downloads/
   * Select "Custom" installation, under "Programming languages" select "Visual C++"
   * You can de-select "Microsoft Foundation Classes for C++" in the child elements to save about 2GB of disk space.

1. Install Qt, including the Visual Studio tools
   1. Download the Qt Online Installer from https://www.qt.io/download-qt-installer
   1. De-select all components
   1. Expand the latest version (the top item) and select **MSVC 2017 32-bit**
   1. Click **Next **to install the selected tools

1. Install MinGW-w64

1. Install CMAKE

1. Install Python 2.7 (32-bit)

1. Install PIP

1. Install PyQt4 (32-bit)

1. Install PThreads

1. Install GCC for ARM

1. Install LibSDL

1. Install CLANG