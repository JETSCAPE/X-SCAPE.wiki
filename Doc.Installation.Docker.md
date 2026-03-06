## Using X-SCAPE via Docker
Docker is a software tool that allows one to deploy an application in a portable environment. A docker *image* can be created for the application, allowing any user to run a docker *container* from this image. We have prepared a docker image for the X-SCAPE environment, which allows you to use X-SCAPE on Windows, MacOS or Linux without installing a long list of pre-requisites or worrying about interference with software you already have installed. Step-by-step instructions are provided below.

For those unfamiliar with Docker: To illustrate what this will look like, consider the following standard workflow. In a terminal on your machine (call it Terminal 1), you will clone X-SCAPE — this terminal is on your *host* machine — just a standard, typical terminal. In another terminal (call it Terminal 2), you will invoke a command that runs a pre-defined docker container. Terminal 2 then lives entirely inside this docker container, completely separated from your host machine. It can only access the files that are inside that pre-defined docker container — and not any of the files on your host machine — unless we explicitly share a folder between them.

The standard workflow that we envision is the following: You will share the folder containing X-SCAPE between the host machine and the docker container. Then, anytime you want to **build** or **run** X-SCAPE, you must do it inside the docker container. But anytime you want to edit text files (e.g. to construct your own configuration file), or analyze your output files, you can do this from your host machine (which we recommend). Simple as that: Depending which action you want to do, perform it either on the host machine, or in the docker container, as appropriate — otherwise it will not work.

[Windows Instruction](https://github.com/JETSCAPE/X-SCAPE/wiki/Doc.Installation.Docker.Windows)

[Linux Instruction](https://github.com/JETSCAPE/X-SCAPE/wiki/Doc.Installation.Docker.Linux)

[Mac Instruction](https://github.com/JETSCAPE/X-SCAPE/wiki/Doc.Installation.Docker.MacOS)
