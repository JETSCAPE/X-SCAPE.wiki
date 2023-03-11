### Prerequisites

If you prefer to manually install the pre-requisites, please see the instructions for [macOS](https://github.com/JETSCAPE/X-SCAPE/wiki/Doc.Installation.Manual.MacOS.Prerequisites)
or [Linux](https://github.com/JETSCAPE/X-SCAPE/wiki/Doc.Installation.Manual.Linux.Prerequisites).

### Building X-SCAPE

Clone X-SCAPE:

    git clone https://github.com/JETSCAPE/X-SCAPE.git

Build X-SCAPE:

Note that C++14 or above is required: -DCMAKE_CXX_STANDARD=14

    cd X-SCAPE
    mkdir build
    cd build
    cmake .. -DCMAKE_CXX_STANDARD=14
    make -j4     # Builds using 4 cores; adapt as appropriate