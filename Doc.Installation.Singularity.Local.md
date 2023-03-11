# Using JETSCAPE in a Singularity Container

### Install Singularity

If you already have Singularity installed on your local system, you can skip this step.
From a stand-alone Ubuntu/Debian Linux terminal (or from an Ubuntu/Debian Linux terminal running through the Windows 10 WSL2), enable the NeuroDebian repository from which Singularity can be installed.  Then install Singularity.  Further details are at: https://sylabs.io/guides/3.0/user-guide/installation.html

```
sudo wget -O- http://neuro.debian.net/lists/xenial.us-ca.full | sudo tee /etc/apt/sources.list.d/neurodebian.sources.list && \
    sudo apt-key adv --recv-keys --keyserver hkp://pool.sks-keyservers.net:80 0xA5D32F012649A5A9 && \
    sudo apt-get update

sudo apt-get install -y singularity-container

```

To check that Singularity was installed, check the version number with the following command:

```
singularity --version
```

### Install JETSCAPE in a Singularity Container

Create a Singularity container of JETSCAPE built from the Docker container available on Docker Hub.  Note that tags and container version numbers on Docker Hub (such as **stable** or **v1.4**) do not correspond to tags and version numbers of JETSCAPE.  The versioning on Docker Hub is different.  In most cases, use the **stable** version of the container.

Using the --sandbox flag creates the JETSCAPE Singularity container as a writable directory.  The directory name chosen here is jetbox.  You can create any directory name you prefer.

This command creates the Singularity container with the required software prerequisites to run JETSCAPE.  If you have administrative privileges, using **sudo** is preferred.  Building without **sudo** is possible, but might not work on some older kernels.

```
sudo singularity build --sandbox jetbox docker://jetscape/base:stable
```

Shell into the newly built container.  $HOME is mounted by default.  If you have administrative privileges, using **sudo** is preferred.  Running without **sudo** is possible, but might not work on some older kernels.
```
sudo singularity shell --writable jetbox
```

Create a directory called myJETSCAPE. You can create any directory name you prefer.  CD into the new directory and clone JETSCAPE.
```
mkdir /myJETSCAPE
cd myJETSCAPE
git clone https://github.com/JETSCAPE/JETSCAPE.git
```

CD into the cloned repository.  Create a directory called build.  CD into the build directory and build JETSCAPE. Note that C++14 or above is required: -DCMAKE_CXX_STANDARD=14

```
cd JETSCAPE
mkdir build
cd build
cmake .. -DCMAKE_CXX_STANDARD=14
make -j4    # Builds using 4 cores; adapt as appropriate
```

Without leaving the interactive Singularity container, run JETSCAPE passing in the *jetscape_user_PP19.xml* file from the config directory to test the installation.

```
./runJetscape ../config/jetscape_user_PP19.xml
```
