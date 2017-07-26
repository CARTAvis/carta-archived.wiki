# Steps before building CARTA

## Step1 - Install basic build tools

Paste the the following script part into your terminal to install. Ignore this step if you already have compatible version of them but you need modify some path by yourself.

On Linux, CARTA's gcc/g++ minimal requirement is >=4.8.1, to use c++11 full features.

CentOS 7:

```
sudo yum -y update;\
sudo yum -y install gcc gcc-c++ make cmake git subversion-libs unzip wget
```

Ubuntu 16.04:
```
sudo apt-get -y update;\
sudo apt-get -y install gcc g++;\
sudo apt-get -y install make cmake git subversion unzip wget curl
```

Mac 10.11, 10.12:

**Install Xcode and get its c++ compiler**

On Mac, its g++ compiler is called clang and its standard c++ lib is **libc++**. Command **g++** is linking to clang. Do the following to install.

- Install Xcode 7/8 from **App Store**.
- Launch Xcode 7/8 or type `xcodebuild -license` to accept the license
- Type `xcode-select --install` to install xcode command line tools.

**Install Homebrew and wget**

1. get Homebrew from https://brew.sh/.
2. brew install wget

## Step2 - Choose your working space (folder) of CARTA and clone source code of CARTA
Current `CARTAvis` uses the following folder structure

```
../CARTAvis (this git project folder)
../CARTAvis-externals (the Qt project setting of CARTAvis will look for this folder which collects Third-Party libs)
```
Which means there must be something outside the source code directory, and this way may not good enough, we will improve later. So the current suggested way is to choose a `root` folder to be your `CARTA working folder`, like this

```
~/cartawork/CARTAvis
~/cartawork/CARTAvis-externals
```

**Create this working folder**, alias `your-carta-work`(will use variable CARTAWORKHOME to store this path somewhere),  then

1. cd `your-carta-work`
2. `git clone https://github.com/CARTAvis/carta.git CARTAvis`

p.s. Since `CARTAvis` is the old git repo name and used in some testing and building scripts, use new name `carta` may be OK when developing but may happen issues at other time, so just rename `carta` to `CARTAvis` when git cloning.

## Step3 - Download and install + Qt 5.3.2 library + latest Qt Creator (4.2.x)

CARTA uses Qt 5.3.2 and it uses QtWebKit which exists in Qt 5.3, 5.4, 5.5. Start from Qt 5.6, its installer does not include QtWebkit but people can be build it from Qt source code. QtWebKit is replaced by QtWebEngine framework which is based on Chromium.

It is encouraged to use newest IDE to get more good development features. You can use only command line without Qt Creator, or use the other IDE, such as **Xcode**, **Eclipse** or **IntelliJ IDEA**.

cd `your-carta-work`, then   

### On Linux, execute prepared script to install, or you can use the below Mac's way on Linux
`sudo ./CARTAvis/carta/scripts/installqt5.3.sh` which does the following things

1. download Qt online installer `qt-unified-linux-x64-2.0.5-online.run` under your ~/download folder
2. install needed package before launching Qt 5.3.2 installer
3. Please choose **/opt/Qt** as the installed position. You can install in other position but you need to change Qt path in the following scripts. (This path may not be good enough, will change to use default path later)
4. During installing, uncheck 5.8 and check Qt 5.3 and keep Qt Creator 4.2.x checked.

Qt 5.3 is for following things:

1. To build CARTA.
2. To build Qwt 6.1.2 needed by CARTA in some scripts.  

### On Mac, download Qt installers to install Qt Creator and Qt 5.3.2

Download Latest Qt creator (4.2.x) + (optional) Qt : http://ftp.jaist.ac.jp/pub/qtproject/archive/online_installers/2.0/qt-unified-mac-x64-2.0.5-online.dmg

Please use **~/Qt** as your installation location.

You need to do the following patch for Qt on Mac.

1. One issue about Xcode + Qt 5.3 (5.5, 5.6 do not need). In $HOME/Qt/5.x/clang_64/mkspecs/qdevice.pri, Change `!host_build:QMAKE_MAC_SDK = macosx10.8` to `!host_build:QMAKE_MAC_SDK = macosx`. Ref: http://stackoverflow.com/questions/26320677/error-could-not-resolve-sdk-path-for-macosx10-8

2. one issue about Xcode 8 + Qt (< Qt 5.8). In Qt/5.x/clang_64/mkspecs/macx-clang/qmake.conf, chanage `QMAKE_MACOSX_DEPLOYMENT_TARGET = 10.7` to `QMAKE_MACOSX_DEPLOYMENT_TARGET = 10.10` (or 10.9 is used Qt 5.8 by default, Qt 5.7 uses 10.8). Ref: http://stackoverflow.com/questions/24243176/how-to-specify-target-mac-os-x-version-using-qmake.

3. Xcode 8 + Qt (Not always happen, fix when it happen). When this error, **Qt Creator - Project ERROR: Xcode not set up properly. You may need to confirm the license agreement by running /usr/bin/xcodebuild** happens, open Qt_install_folder/5.x/clang_64/mkspecs/features/mac/default_pre.prf, replace `isEmpty($$list($$system("/usr/bin/xcrun -find xcrun 2>/dev/null")))` with `isEmpty($$list($$system("/usr/bin/xcrun -find xcodebuild 2>/dev/null")))`. Ref: http://stackoverflow.com/questions/33728905/qt-creator-project-error-xcode-not-set-up-properly-you-may-need-to-confirm-t.

### If you choose your preferred position to install Qt 5.3.2

Setup QT5PATH variable, like `QT5PATH=/opt/Qt/5.3/gcc_64/bin`, this is to build Qwt in the following step.

### [Experiment] Use Qt 5.7 + Community QtWebKit package on Mac

1. Get Webkit from https://github.com/annulen/webkit/releases/, use QtWebKit Technology Preview 4 or Qt 5.7 or Preview 5 for  Qt 5.8.
2. [Fix] Workaround for users of Xcode withi this package http://qt5blogger.blogspot.tw/ or https://www.evernote.com/l/AAb6tTinxbtICqWZmwYpM8ttghOKyB_MH_E

## Step4 - Install most Third Party libraries, some are built from source code

cd `your-carta-work`, execute `sudo ./CARTAvis/carta/scripts/install3party.sh`

## Step5 - Build CASA libraries

**Mac 10.11/10.12:**

1. Use Homebrew and Macports to install needed libraries first, follow this guide,
https://github.com/CARTAvis/carta/wiki/Install-Third-Party-For-CARTA-CASA-On-Mac

2. `export PATH=/usr/local/Cellar/qt/4.8.7_3/bin:$PATH` to build qwt 6.1.0 in `buildscript.sh`

3. cd `your-carta-work`, execute `sudo ./CARTAvis/carta/scripts/buildcasa.sh`.

4. After building CASA libraries, **brew unlink qt** to remove symbolic link of Qt 4.8 from `PATH`. Otherwise, it will find out Qt 4.8 headers and libs when building CARTA which only need Qt 5.3.2 or higher Qt.

**CentOS 7:**

The `buildcasa.sh` will use `yum` to install specific version of gcc, g++ compilers (4.9.2) and GFortran from casa yum repo. But of course you can use any installed build tools. Just specify the path of them into cmake flag of building casa part in `buildcasa.sh`.

cd `your-carta-work`, execute
`sudo ./CARTAvis/carta/scripts/buildcasa.sh`, which does the following things

1. Use **yum install qt-devel.x86_64 qt.x86_64** to get Qt 4.8.5.
2. Use Qt 4.8.5 to build needed Qwt 6.1.0.
3. svn checkout casa source code into `$CARTAWORKHOME/CARTAvis-externals/ThirdParty/casa/trunk/`, then use Qt 4.8.5 to build CASA libraries.

The default build flag for CASA I try is `make -j2`, and this is a compromise way. Only `make` is very slow but setting more than 2 let the possibility of building fail become higher, since to no official support of building casa. You can try other flags to build (e.g. `make` to guarantee success or more than `2`). Also `make -j` may not be the fatest (and it may also hang on your computers). The faster `n` in `make -j(n)` is according your environment and may be different.

**Ubuntu 16.04:**

Same as CentOS, use `apt-get install libqt4-dev` to install **Qt 4.8.7** (the build script has changed to use this but not test yet). More installable modules: `apt-get install libqt4-dev-tools qt4-doc qt4-designer qt4-qtconfig libqt4-debug? libqt4-gui?`.

Old way (approved), previous version of `buildcasa` script, downloads the source code of Qt 4.8.5 (269MB) to build** and install it into `/usr/local/Trolltech/Qt-4.8.5/`, take hours. Keep in mind that you **can not** ignore executing the previous steps of `buildcasa.sh` which install some `dbus` related libraries which are needed by QtDbus module, which is neeed for **code submodule**.

**TODO**:
Now we switch to use `apt/yum` to install built Qt 4.8.x to build casa submodue, code. Need to investigate do they supply static version Qt lib? It may let final casa and needed Qt libs bigger. Ubuntu: check /usr/lib/x86_64-linux-gnu, seems not having static version, like libQtGui.a.   


### Some notes about Casa:

#### 1.CARTA use two submodule of Casa

The main code repo of Casa is https://svn.cv.nrao.edu/svn/casa/trunk/

There are some main submodule

1. casacore: in trunk, svn external of the above url. It is in GitHub and also can be cloned by Git (GitHub supplies svn).
    https://github.com/casacore/casacore
2. code (reply on casacore)
3. gcwrap
4. asap (in trunk, it uses svn external)

We only use `casacore` and `code`. Regarding `code`, we mainly use **code/imageanalysis** and its dependency is **code/stdcasa and code/components**.

#### 2. Dependency between Carta and Casa

Some of third-party libraries they use are the same,  but may use different version. Here is the list.

1. cfitsio
2. wcslib (CARTA build from source code and its default configure seems to have pgplot. casa: after installing wcslib from apt/yum, casa-code still needs people to install pgplot)
3. flex
4. bison
5. gsl (CARTA uses 2.1 version of gsl source code to build, and casa/code seems not require specific version and we usually install apt/ym version, 1.5 for casa/code)
6. blas lib. (required when building GSL, also when building casacore)
7. GFortran (CARTA uses ast library which uses GFortran, and casacore uses this, too)
8. ~~Qt. (CARTA uses Qt>=5.3.x. casa & its needed qwt uses 4.8.x)~~  
9. ~~qwt (we need two version. 6.1.2 is built by the same Qt versoin used by CARTA, Qt>=5.3.x. casa submodule, code uses 4.8.x to build qwt 6.1.0)~~
9. Python and numpy (should be ok. CARTA:2.7. casa:2.7/3.5)

#### 3.How to change the revision of casa we use to build

Go to `buildcasa.sh`, change the svn revision of casa we use to checkout. Now we use a fixed revision around September, 2016.

#### 4.Start from August, 2016 to November, 2016, namespace of casa libs was changing

It transited from **casa::** to **casacore::**. So do not use the combination of the submodules (casacore and code) during this time.

# Build CARTA program

## Step1 - Choose the location of build folder

Suggested path:

`mkdir -p $CARTAWORKHOME/CARTAvis/build`

## Step2 - Build needed Qooxdoo JavaScript UI files of CARTA

cd `your-carta-work/CARTAvis/carta/html5/common/skel`, execute one of the following:

Build everything: debug version + release version + API Doc (~12MB)
```
./generate.py
```
Or build debug version of UI
```
./generate.py source-all
```
Or build release version of UI (it seems serverIndexRelease.html does not use this, need figure out later)
```
./generate.py build
```

This step is not necessary to be executed before buliding CARTA (Qt c++ program). Without this, you will see blank UI when you launching CARTA. Also, if you just modify JavaScript UI file but do not add new JavaScript class, you do not need to build again.   

p.s. we have not applied release build for our production/deployment but we will do it.

## Step3 - use command line to build

1. Install required libraries when building CARTA

    CentOS 7:
    ```
    ## gstreamer libs are needed by Qt (webkit).
    ## python-devel will install Python.h (should be 2.7)
    ## sudo yum -y install python-devel; (will be installed when building casa)
    ```
    Ubuntu 16.04:
    ```
    sudo apt-get -y install libgstreamer0.10-dev gstreamer0.10-plugins-base

    ## seems no need to manually install the below
    ## sudo apt-get -y install libpython2.7-dev; #(or  python-dev?)
    ```

2. Setup Qt5 path

    Linux: `export PATH=/opt/Qt/5.3/gcc_64/bin:$PATH` or `your Qt Path`.

    Mac: `export PATH=$HOME/Qt/5.x/clang_64/bin:$PATH`. You can type `qmake --versoion` to check the current Qt version.  

3. `cd $CARTAWORKHOME/CARTAvis/build`
4. `qmake NOSERVER=1 CARTA_BUILD_TYPE=dev $CARTAWORKHOME/CARTAvis/carta -r`
5. `make -j2`

**CARTA_BUILD_TYPE** can be

1. release
2. bughunter (for debugging/debugger, having symbol information, also it is the only one which uses **-O0** (no optimization) instead of using **-O2** optimization.  
3. dev (having more logs than release, but no debug symbol for debugging)

### Use Qt creator to build and debug (will complement this part later)

On Mac: follow this guide to setup. https://www.evernote.com/l/AAZdslIM_Z5IH7gfaWdQ6v6XLgEJ-CWxVcE

On Linux: Work in progress.

### Use Other IDE to build and debug

Work in progress.

## RegionDS9 plugin Issue on Ubuntu
1. For Ubuntu, you need to build flex 2.5.37 to get a working RegionDS9 plugin. Otherwise you may encounter builing/launching CARTAb fail. Current build scripts (e.g. install3party does not cover building flex)
