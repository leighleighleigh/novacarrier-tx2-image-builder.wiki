# Ubuntu 20, ROS2 Foxy, PyTorch, and CUDA, on the Jetson TX2
```
Author: Leigh Oliver, a member of the Monash Nova Rover team.
Last tested: 08/09/2022
```

This guide contains a full step-by-step process, and it is recommended to run the commands line-by-line, rather than copying entire blocks at a time.

## Requirements

- Jetson TX2 Devkit, with a fresh installation of JetPack R32.6.1
- MicroUSB cable
- HDMI Monitor + keyboard and mouse, *or*
- Ethernet cable for SSH + a computer to SSH from

## Step 1 - Prepare Ubuntu 18 for upgrade

Start by opening a terminal on the Jetson, and validate the JetPack version installed.
If the output does not match - follow NVIDIA’s guide on re-installing the correct JetPack version.

```bash
# Check JetPack version
nvidia@tegra-ubuntu:~$ cat /etc/nv_tegra_release 
# R32 (release), REVISION: 6.1, GCID: 27863751, BOARD: t186ref, EABI: aarch64, DATE: Mon Jul 26 19:36:31 UTC 2021
nvidia@tegra-ubuntu:~$
```

Next, we will ensure all our software is up to date. 
This may take a while, and may prompt for Yes/No questions as certain packages (such as Docker) are upgraded.
It should take at most 30 minutes.

```bash
# Step 1.1, upgrade apt packages
sudo apt update
sudo apt upgrade -y
```
Last, we need to remove **Chromium** from the installation. It causes a small bug during upgrade, so it's easier to re-install it later.

```bash
sudo apt remove -y chromium-browser
```

## Step 2 - Start the upgrade

Upgrading major OS version on Ubuntu is handled by the `do-release-upgrade`  tool.

However, running this tool right now will cause an error message:

```bash
# Error message you would encounter 
nvidia@tegra-ubuntu:~$ do-release-upgrade 
Checking for a new Ubuntu release
In /etc/update-manager/release-upgrades Prompt 
is set to never so upgrading is not possible.
```

Thankfully we can just follow the instructions, and change the `/etc/update-manager/release-upgrades`  file to allow upgrading.

```bash
# Open the file using your editor of preference, e.g
sudo vim /etc/update-manager/release-upgrades
# and change the line from...
Prompt=never
# to...
Prompt=lts
# save and quit
:wq
```

**Before we run** `do-release-upgrade` again, let us prepare a `screen` session in the background.
This is especially important when using an SSH connection, because we don’t want our upgrade to be interrupted if the network goes offline.

```bash
sudo apt install -y screen
screen -S upgrade
# You are now in a screen named 'upgrade'
do-release-upgrade
# FOLLOW THE PROMPTS (type password and enter 'yes' a few times)
# You may have to press [Enter] a few times too, keep watching for atleast the first 5 minutes of the upgrade.
# When asked about config file version, choose the MAINTIANER / NEW version!!!
# (Y/I)
```

*This upgrade will take some time - go get a cuppa tea!*

## Step 3 - Hello Ubuntu 20!

If all goes well, you may reboot the Jetson and boot-up into a fully-functional Ubuntu 20 installation!
It might be important to note that this installation still runs the `4.9.253-tegra` version of the Linux kernel. 
Normally, regular Ubuntu 20 will come out-of-the-box with kernel `5.4`. 
This might cause issues with `snap` applications, but generally everything else seems to be working fine.

If you **don't need CUDA, or PyTorch with CUDA**, you can stop here! Go install [ROS2 Foxy](https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Debians.html#install-ros-2-packages) or something!

## Step 4 - CUDA

Installing CUDA 10.2 is really easy, because it's available in NVIDIA's application repositories.

```bash
sudo vim /etc/apt/sources.list.d/nvidia-l4t-apt-source.list
# Uncomment the two lines there (remove the # symbol infront of them)
# (These were commented automatically during the do-release-upgrade step.)

# Update 
sudo apt update
# Install Cuda and Cuda neural network libraries!
sudo apt install -y nvidia-cuda nvidia-cudann8
# Let it go for a while
```

## Step 5 - PyTorch with CUDA

Unfortunately we must build PyTorch from source code, so that it can be built against CUDA 10.2 and Python 3.8. 
This will take a while, but will produce a ‘wheel’ file which we can re-use on later installations. 
Since we’ve already done this build process in the past, you can just use the wheel file - but it’s good to know how to re-build it in the future, if needed!

### Install PyTorch from pre-built binary wheel
```bash
# Probably good to install these libraries, just in case
sudo apt install -y libopenblas-dev libatlas-base-dev liblapack-dev libopenmpi-dev cmake
sudo apt install -y python3-pip python3-venv
# Upgrade pip
pip3 install -U pip

# Install torch v1.10.0
wget -O torch-1.10.0-cp38-cp38-linux_aarch64.whl https://github.com/leighleighleigh/novacarrier-tx2-image-builder/releases/download/u20-beta/torch-1.10.0-cp38-cp38-linux_aarch64.whl
python3 -m pip install torch-1.10.0-cp38-cp38-linux_aarch64.whl

#python3 -m pip install torchvision==0.11.1
wget https://github.com/leighleighleigh/novacarrier-tx2-image-builder/releases/download/u20-beta/torchvision-0.11.0a0+fa347eb-cp38-cp38-linux_aarch64.whl
python3 -m pip install torchvision-0.11.0a0+fa347eb-cp38-cp38-linux_aarch64.whl
```

### Build PyTorch from source
Huge thanks goes to members of the NVIDIA forum who maintain the `.patch` files for this source-build.

```bash
# Install deps
sudo apt install -y libopenblas-dev libatlas-base-dev liblapack-dev libopenmpi-dev cmake
sudo apt install -y python3-pip python3-venv
# Upgrade pip
pip3 install -U pip

### PYTORCH SOURCE CLONE + PATCH
# Get pytorch source, v1.10
git clone https://github.com/pytorch/pytorch.git
cd pytorch
git checkout release/1.10
# IMPORTANT
git submodule update --init --recursive --jobs 0
# Apply patch file, which fixed CUDA on Jetson devices.
# This is provided by NVIDIA maintainers.
wget https://gist.githubusercontent.com/dusty-nv/ce51796085178e1f38e3c6a1663a93a1/raw/4f1a0f948150c91f877aa38075835df748c81fe5/pytorch-1.10-jetpack-4.5.1.patch
git apply pytorch-1.10-jetpack-4.5.1.patch

### CUDA LIBRARY PATHS
# !!! Add these lines to our bashrc !!!
echo '### CUDA LIBS
export CUDA_HOME=/usr/local/cuda-10.2
export PATH=/usr/local/cuda-10.2/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda-10.2/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc

### BUILD ENVIRONMENT FLAGS
# Setup build vars
export USE_NCCL=0
# skip setting this if you want to enable OpenMPI backend
export USE_DISTRIBUTED=0
export USE_QNNPACK=0
export USE_PYTORCH_QNNPACK=0
export TORCH_CUDA_ARCH_LIST="5.3;6.2;7.2"
export PYTORCH_BUILD_VERSION=1.10.0  # without the leading 'v', e.g. 1.3.0 for PyTorch v1.3.0
export PYTORCH_BUILD_NUMBER=1

### PYTORCH DEPENDS + TOOLS
pip3 install -r requirements.txt
pip3 install scikit-build
pip3 install ninja

# FIX GCC VERSION, as per this post
# https://stackoverflow.com/questions/6622454/cuda-incompatible-with-my-gcc-version
export MAX_GCC_VERSION=8
sudo apt install gcc-$MAX_GCC_VERSION g++-$MAX_GCC_VERSION
sudo ln -s /usr/bin/gcc-$MAX_GCC_VERSION /usr/local/cuda/bin/gcc 
sudo ln -s /usr/bin/g++-$MAX_GCC_VERSION /usr/local/cuda/bin/g++

# FORCE REPLACE CC AND C++ TO V8
# This is because Ubuntu 20 comes with a newer GCC, but PyTorch 1.10 and CUDA want an older version.
# (Might be good to un-do these changes later but idk)
sudo rm /usr/bin/cc
sudo rm /usr/bin/c++
sudo ln -s /usr/bin/gcc-7 /usr/bin/cc
sudo ln -s /usr/bin/g++-7 /usr/bin/c++

### BUILD PYTORCH
# Enable max performance
sudo nvpmodel -m 0     # on Xavier NX, use -m 2  instead (15W 6-core mode)
sudo jetson_clocks

# Clean a partial build if needed
python3 setup.py clean

# Start build.... this takes 14 hours, no joke.
python3 setup.py bdist_wheel

### TEST PYTORCH
# You will want to move to a different folder - if you 
# 'import torch' while sitting near the pytorch source code, it will try to IMPORT THE SOURCE CODE
# DONT DO THAT!!!
# MAKE A VIRTUAL ENVIRONMENT INSTEAD
cd
python3 -m venv testenv
source ./testenv/bin/activate
# Install these guys into the venv
python3 -m pip install ~/pytorch/dist/torch-1.10.0-cp38-cp38-linux_aarch64.whl
python3 -m pip install numpy

# OPTIONAL install torchvision package
# (The pre-built one here in the repo should help solve weird pytorch/torchvision version errors you may encounter)
# (Regardless, version 0.11.1 is needed for our torch version of 1.10.0)
#python3 -m pip install torchvision==0.11.1
wget https://github.com/leighleighleigh/novacarrier-tx2-image-builder/releases/download/u20-beta/torchvision-0.11.0a0+fa347eb-cp38-cp38-linux_aarch64.whl
python3 -m pip install torchvision-0.11.0a0+fa347eb-cp38-cp38-linux_aarch64.whl


# Now you can move onto...
```

## Step 6 - Validating PyTorch + CUDA is working

```python
import torch
print(torch.__version__)
print('CUDA available: ' + str(torch.cuda.is_available()))
print('cuDNN version: ' + str(torch.backends.cudnn.version()))
a = torch.cuda.FloatTensor(2).zero_()
print('Tensor a = ' + str(a))
b = torch.randn(2).cuda()
print('Tensor b = ' + str(b))
c = a + b
print('Tensor c = ' + str(c))
```