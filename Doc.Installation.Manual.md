### Prerequisites

If you prefer to manually install the pre-requisites, please see the instructions for [macOS](https://github.com/JETSCAPE/X-SCAPE/wiki/Doc.Installation.Manual.MacOS.Prerequisites)
or [Linux](https://github.com/JETSCAPE/X-SCAPE/wiki/Doc.Installation.Manual.Linux.Prerequisites).

### Building X-SCAPE

Clone X-SCAPE:

    git clone https://github.com/JETSCAPE/X-SCAPE.git

Build X-SCAPE:

    cd X-SCAPE
    mkdir build
    cd build
    cmake ..
    make -j4     # Builds using 4 cores; adapt as appropriate