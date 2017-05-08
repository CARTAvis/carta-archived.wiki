Welcome to the CARTA wiki!

### Build and Third party

[How to build CARTA in Mac, CentOS and Ubuntu](https://github.com/CARTAvis/carta#introduction-to-build-run-and-deploy-desktop-ver-of-carta-viewer-on-mac-and-linux)

[Install Third party libraries for building CARTA & CASA On Mac](https://github.com/CARTAvis/carta/wiki/Install-Third-Party-For-CARTA-CASA-On-Mac)

[Run dockerized CARTA within 5 minutes](https://github.com/CARTAvis/carta/wiki/docker-carta)

To test anything by Docker way, either using ubunto or CentOS:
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
