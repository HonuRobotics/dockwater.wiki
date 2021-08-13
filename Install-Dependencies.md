## Step 1: Install Docker
* Follow the [Docker installation instructions](https://docs.docker.com/engine/install/ubuntu/).
* Complete the [Linux Postinstall steps](https://docs.docker.com/engine/install/linux-postinstall/) to allow you to manage Docker as a non-root user.

## Step 2: Set up Nvidia Container Toolkit
* Follow Nvidia's instructions to install the [Nvidia Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#setting-up-nvidia-container-toolkit) for Ubuntu.

**Note**: For Step 3(below; using rocker), you need a specific Nvidia driver. You may change the driver at Additional drivers on ubuntu settings. Be sure to reboot and check with `nvidia-smi` that the driver is loaded.
* Ubuntu 16.04 : nvidia-384
* Ubuntu 18.04 : nvidia-390
* Ubuntu 20.04 : nvidia-driver-460

## Step 3: Install Rocker
* Install [Rocker](https://github.com/osrf/rocker) using one of the methods given in the official [installation instructions](https://github.com/osrf/rocker#installation) (either using `apt` with the Debian package or using `pip` install).

**Note**: Some use cases and `run.bash` options currently require installing the latest version of rocker using the instructions listed in the "Development" section. These include
* experimental CUDA library support
* overriding the local user name to produce the CI image
* novnc
* mounting local directories other than `home`