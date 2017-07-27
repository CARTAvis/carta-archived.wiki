# This has been update to the latest build steps. But not tested well.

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

4. Travis CI only supports Homebrew.

**So we just use Homebrew**

# Install CASA's needed libraries before building CASA

## step1 -Install Homebrew

Install from https://brew.sh/.

### step2: Install the following libraries from **Homebrew**, can not use **sudo** !!

The below just are the reference. They are from

1. https://github.com/CARTAvis/carta/blob/develop/carta/scripts/installLibsForCASAonMac.sh (where most are from)
2. gcc, Qt and cmake.

```
### Basic tools
brew install cmake
brew link --overwrite cmake

## Not sure if the target three submodules need Qt but cmake's check will check if Qt exists
if sw_vers -productVersion | grep 10.12 ; then
  echo "it is 10.12"
  brew install https://github.com/CARTAvis/homebrew-tap/releases/download/0.1/qt.5.7-5.7.1.sierra.bottle.tar.gz
else
  echo "it is 10.11"
  brew install https://github.com/CARTAvis/homebrew-tap/releases/download/0.1/qt.5.7-5.7.1.el_capitan.bottle.tar.gz
fi

### For building libsakura
brew install https://raw.githubusercontent.com/Homebrew/homebrew-core/0ee09d116505e7a5cbc4e2b94335fca82a69e146/Formula/doxygen.rb
brew install eigen@3.2 ## eigen is 3.3.3 but its 3.3.3 is not compatible with libsakura 4.0.2065
brew install https://raw.githubusercontent.com/Homebrew/homebrew-core/712fb0b23bad079214c28e325cd82548b216dcab/Formula/log4cxx.rb

### For CASA - submodule - casacore & ast which is needed by CARTA
## install gcc, only use its gfortran
if sw_vers -productVersion | grep 10.12 ; then
  echo "it is 10.12"
  brew install https://github.com/CARTAvis/homebrew-tap/releases/download/0.1.2/gcc-7.1.0.sierra.bottle.tar.gz
else
  echo "it is 10.11"
  brew install https://github.com/CARTAvis/homebrew-tap/releases/download/0.1.2/gcc-7.1.0.el_capitan.bottle.tar.gz
fi

### For CASA - submodule - casacore
brew install https://raw.githubusercontent.com/Homebrew/homebrew-core/cb79fc2ec2c5fcebf35f7bf26bb7459c9f87ae0b/Formula/fftw.rb
brew install https://raw.githubusercontent.com/Homebrew/homebrew-core/198f8903db0bb77f1b84e19e020c6f825210433d/Formula/boost-python.rb ## also used by code submodules

### For CASA - submodule - code - imageanalysis, stdcasa, components, the following all are needed by **submodule-code**
brew install readline

# PGPLOT: 5.2.2_2.
# We modify code's cmake to build without pgplot but the cmake's check is still there, so keep installing pgplot to pass the check. imageanalysis's testing code needs this (`<casa/System/PGPlotter.h>`) but we remove the testing part of it. casacore's lattices' source codes have "pgplot" insdie but seems not need pgplot when compiling casacore
// if you already have xquartz installed, it will not install again. this is needed by pgplot
brew cask install xquartz
brew install --ignore-dependencies https://raw.githubusercontent.com/Homebrew/homebrew-core/1fa20e6da369410aa02a7d467ac0d24f36579d13/Formula/pgplot.rb

brew install https://raw.githubusercontent.com/Homebrew/homebrew-core/70cdd3ed9ab1e4b7721f9884d363745e46a68539/Formula/dbus.rb # To pass cmake's check

brew install libxml2
brew install https://raw.githubusercontent.com/Homebrew/homebrew-core/8bac3e33d64f57a18b328b8284d37cb40979c481/Formula/xerces-c.rb

```

### step3: build some needed libraries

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

casa source code: https://open-bitbucket.nrao.edu/scm/casa/casa.git. We also use its submodule, https://github.com/casacore/casacore

Steps:
1. comment `git apply casacodereduce3.diff` in `buildcasa.sh` of https://github.com/CARTAvis/carta

2. Use CASA's MacPorts' pgplot to replace Homebrew's pgplot which will let the build whole code submodules fail. Execute the following, its reference article is https://safe.nrao.edu/wiki/bin/view/Software/CASA/CasaEnvSetupOSX1011

    ```
    cd /opt/casa/ports
    // contact AISAA/NRAO to get the lateset diff
    sudo svn patch pgplot.diff
    sudo port -v selfupdate
    sudo /opt/casa/02/bin/port install pgplot +gcc5
    ```

3. Build.
