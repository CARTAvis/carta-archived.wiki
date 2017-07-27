Welcome to the CARTA wiki!

### Build and Third party

We have several building documents for different cases.

1. [Step by Step] build CARTA Desktop in CentOS and Ubuntu: https://github.com/CARTAvis/carta/wiki/build. It includes Mac platform but the section to install some needed libraries from Homebrew is not update to date.

2. All in one script to build and packaging Desktop version on Mac. Follow this guide, https://github.com/CARTAvis/carta/wiki/oneClickToBuildCARTAMacDesktop(Draft)
    - This guide uses this script, https://github.com/CARTAvis/carta/blob/upgradeToNewNamespace/carta/scripts/ci_mac.sh.
    - This script will result in build but you can use it to complete every setting.
    - This script does not exist in `develop` branch anymore but you still can download it to run. This article introduces how to do it.       


3. On Travis CI, we uses `.travis.yml` to execute the following 4 scripts to produce auto Mac builds.
    - ci_mac_thirdparty.sh
    - ci_mac_buildcasa.sh
    - ci_mac_buildcarta.sh
    - ci_mac_packaging.sh
    - ci_mac_common.sh (this is called by the other scripts)

### Run dockerized CARTA

[Run dockerized CARTA within 5 minutes](https://github.com/CARTAvis/carta/wiki/docker-carta)

When using a Ubuntu or CentOS docker image
[Tips to run a desktop application which uses x11 window in Docker](tips_x11_docker)

### Coding part

[How to write plugins](http://carta-viewer.readthedocs.io/en/latest/developer/contribute/Writinganimageplugin.html#writing-the-plugin)

[Coding Style - Draft](https://github.com/CARTAvis/carta/wiki/coding-style)

#### Build doxygen documents on Mac

1. brew install graphviz
2. brew install doxygen
3. cd `your-carta-work`/CARTAvis/carta/cpp/docs
4. mkdir -p ../../../docs/build/doxygen/
5. doxygen Doxyfile
6. open  ../../../docs/build/doxygen/html/index.html

optional:
setup `UML_LOOK = YES` in `Doxyfile`.

### Legacy

[[CASA CARTA Data Analysis]]
