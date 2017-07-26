# Not update to date, do not use this. 

## step1 - Install Xcode and get clang compiler

To get c++ compilers (clang) on Mac (type g++ on Mac is linking to clang). Do the following,

- Install Xcode 7/8 from **App Store**.
- Launch Xcode 7/8 or type `xcodebuild -license` to accept the license
- Type `xcode-select --install` to install xcode command line tools.

## Homebrew vs Macports

This guide is plan to use Homebrew as the main package manager of third-party libs. Base on the following things,

1. It has `bottle` mechanism to encourage people to install built-libs. **Macports** tend to build everything. But `CARTA + CASA` needs a lot of libraries, to lower the consuming time, using `Homebrew` is better.

2. **Homebrew** is GitHub based so that people can easily browse the installation script and modify.

3. It tends to use system-built in libraries if it is possible, such as Mac's **c++-clang** compilers and Python. **Macports** tends to build and install a small OS in your system. The previous is a lightweight and less trouble way. Think about multiple version of Python issue.  

**But we still need Macports to install some libraries which are missing from Homebrew**

## step2 -Install CASA's MacPorts to install libraries needed by casa

Referecne: https://safe.nrao.edu/wiki/bin/view/Software/CASA/CasaEnvSetupOSX1011. We will ignore some steps we do no need in the reference, since we will not build all **casa submodules**.

You can type one by one command, or save it as script file, then **sudo sh macports.sh** to execute.
```
# Download, Unpack and Install Macports
curl -o MacPorts-2.3.4.tar.gz https://distfiles.macports.org/MacPorts/MacPorts-2.3.4.tar.gz
tar zxf MacPorts-2.3.4.tar.gz
cd MacPorts-2.3.4
./configure --prefix=/opt/casa/02 --with-macports-user=root --with-applications-dir=/opt/casa/02/Applications
make
sudo make install

# Fetch Port Overlay
cd /opt/casa
sudo svn co https://svn.cv.nrao.edu/svn/macports/trunk/ports/

# Configure MacPorts Source
sudo chmod 777 /opt/casa/02/etc/macports/sources.conf
echo 'file:///opt/casa/ports [nosync]' > /opt/casa/02/etc/macports/sources.conf
echo 'rsync://rsync.macports.org/release/ports [default]' >> /opt/casa/02/etc/macports/sources.conf

# Update MacPorts
sudo /opt/casa/02/bin/port -v selfupdate
```

## step3 -Install some libraries of MacPorts into /opt/casa/02, needed by CASA and CARTA

You can choose to use `export PATH=/opt/casa/02/bin:$PATH` to let the commands shorter. If you copy the following content to a script file, please use **sudo** to execute it.

```
# For building casa target submodules,
# actually they do not need these but we need these two to pass cmake's check succesfully.
sudo /opt/casa/02/bin/port install dbus
rm -rf /usr/local/lib/libdbus-cpp* # if old exists, this time will install fail
sudo /opt/casa/02/bin/port install dbus-cpp 

sudo mkdir -p /usr/local/include/dbus-cpp/dbus-cpp
sudo ln -s /opt/casa/02/include/dbus-cpp /usr/local/include/dbus-cpp/dbus-cpp
sudo ln -s /opt/casa/02/lib/libdbus-cpp.dylib /usr/local/lib/libdbus-cpp.dylib

# For building CARTA, these can be installed by ordinary Macports, too.
sudo /opt/casa/02/bin/port install flex  # 2.5.37
sudo /opt/casa/02/bin/port install bison # 3.0.4
```

## Install CASA's needed libraries before building CASA

## step4 -Install Homebrew

Install from https://brew.sh/.

### step5: Install the latest Java JDK. (TODO: JRE may be OK.)
http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

### step6: Install the following libraries from **Homebrew**, can not use **sudo** !! 

```
### Basic tools
brew install cmake
brew link --overwrite cmake
brew install wget

### For building libsakura
brew install doxygen
brew install eigen@3.2 ## eigen is 3.3.3 but its 3.3.3 is not compatible with libsakura 4.0.2065
brew install log4cxx

### For CASA - submodule - casacore
brew install gcc ## only use its gfortran
brew install fftw
brew install boost-python ## also used by code submodules

### For CASA - submodule - code - imageanalysis, stdcasa, components, the following all are needed by **submodule-code**
brew install readline

# PGPLOT: 5.2.2_2.
# We modify code's cmake to build without pgplot but the cmake's check is still there, so keep installing pgplot to pass the check. imageanalysis's testing code needs this (`<casa/System/PGPlotter.h>`) but we remove the testing part of it. casacore's lattices' source codes have "pgplot" insdie but seems not need pgplot when compiling casacore
// if you already have xquartz installed, it will not install again. this is needed by pgplot
brew cask install xquartz 
brew install pgplot

brew install dbus # To pass cmake's check

brew install libxml2
brew install xerces-c

## Qt 4.8. Not sure if the target three submodules need Qt but cmake's check will check if Qt exists
brew tap cartr/qt4
brew tap-pin cartr/qt4
brew install qt # /usr/local/Cellar/qt/4.8.7_3

## brew install cartr/qt4/qwt-qt4, somehow fail, so just build from source code.
```

### step7: build some needed libraries

**cd `your-carta-work`/CARTAvis-externals/ThirdParty**, build libsakura, rpfits there.

If you copy the following as a script, please use `sudo` to execute it to install libsakura into default path, /usr/local.

```
### part1, build libsakura-4.0.2065.
git clone https://github.com/grimmer0125/libsakura

wget -O gtest-1.7.0.zip https://github.com/google/googletest/archive/release-1.7.0.zip
unzip gtest-1.7.0.zip -d libsakura
cd libsakura
ln -s googletest-release-1.7.0 gtest
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_DOC=BOOL:OFF -DSIMD_ARCH=SSE4 \
-DEIGEN3_INCLUDE_DIR=/usr/local/Cellar/eigen@3.2/3.2.10/include/eigen3 ..
make
make apidoc
sudo make install
cd ../../

## in casa-code's cmake, its related parameter is -DLIBSAKURA_ROOT_DIR, but not need now since we install into /usr/local

### part2, Build rpfits-2.24, make sure you are still in `your-carta-work`/CARTAvis-externals/ThirdParty/

wget ftp://ftp.atnf.csiro.au/pub/software/rpfits/rpfits-2.24.tar.gz
tar xvfz rpfits-2.24.tar.gz && mv rpfits rpfits-src
mkdir -p rpfits/lib
mkdir -p rpfits/include
mkdir -p rpfits/bin
cd rpfits-src
export RPARCH="darwin"
export PATH=/usr/local/Cellar/gcc/6.3.0_1/bin:$PATH
make FC=gfortran-6 -f GNUmakefile
cp librpfits.a ../rpfits/lib/
cp rpfex rpfhdr ../rpfits/bin/
cp code/RPFITS.h ../rpfits/include/
```

### (Not necessary) If you want to build whole submodules (folders) of casa-code

Reference source code: https://svn.cv.nrao.edu/svn/casa/trunk/code/.

You should already follow https://github.com/CARTAvis/carta to build CARTA and casa and download casa source code by using `buildcasa.sh`.

The above installation of third-party libraries already are all the needed libraries to build CASA-code. In order to build whole the submodules, you need to

1. Revert this commit https://github.com/CARTAvis/carta/commit/aa4b2d31946955eb17f4234a7055565f5643bcb6 and also delete `svn patch casacodereduce1.diff` in the code, seen in this commit.

2. Revert another commit, https://github.com/CARTAvis/carta/commit/c08c1c6a75d11d612ad1fc7196071de7f0832459

2. Use CASA's MacPorts' pgplot to replace Homebrew's pgplot which will let the build whole code submodules fail. Execute the following, its reference article is https://safe.nrao.edu/wiki/bin/view/Software/CASA/CasaEnvSetupOSX1011

    ```
    cd /opt/casa/ports
    // contact AISAA/NRAO to get the lateset diff
    sudo svn patch pgplot.diff
    sudo port -v selfupdate
    sudo /opt/casa/02/bin/port install pgplot +gcc5
    ```
