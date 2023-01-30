# Relevant Links
 - [Official Intel Page that outlines the issue](https://dev.intelrealsense.com/docs/nvidia-jetson-tx2-installation)
 - https://github.com/IntelRealSense/realsense-ros/issues/2025
 - https://github.com/IntelRealSense/librealsense/issues/8546#issuecomment-800822718
 - https://forums.developer.nvidia.com/t/ros-realsense-d435-on-jetson-tx2-only-15fps-fhd-availlable/62420
 - https://github.com/IntelRealSense/librealsense/issues/4971
 - [Librealsense Nuclino page](https://app.nuclino.com/Nova-Rover-Team/Software/Librealsense-98c03de8-e4ba-47c4-83f0-a00614fa84b8)

# Options
 - Build librealsense2 in a way that avoids the required kernel patches. This boils down to using `-DFORCE_RSUSB_BACKEND=true -DBUILD_WITH_CUDA=true`. **This doesn't seem to work.**
 - ... OR [Apply these kernel module patches](https://github.com/leighleighleigh/librealsense/blob/master/scripts/patch-realsense-ubuntu-L4T.sh) when compiling the tegra kernel (see below)
 - **[!!! ALTERNATIVELY APPLY THE PRE-PATCHED KERNEL MODULES FROM HERE !!!](https://github.com/leighleighleigh/librealsense/releases/tag/v0.0.1)**

# Build from source steps (Jetson TX2 Ubuntu 20)
```bash
# Clone code from Leigh's fork 
git clone https://github.com/leighleighleigh/librealsense

cd librealsense 

# Apply kernel patches (this requires a fair bit of storage space on the Jetson)
# (This can be completed in a chroot environment too, such as during an off-jetson system image build)
# NOTE YOU CAN DOWNLOAD PRE-BUILT ONES AS LINKED ABOVE
./scripts/patch-realsense-ubuntu-L4T.sh

# Get dependencies
sudo apt-get install git libssl-dev libusb-1.0-0-dev pkg-config libgtk-3-dev
sudo apt-get install libglfw3-dev libgl1-mesa-dev libglu1-mesa-dev 

# Setup UDEV rules
sudo cp config/99-realsense-libusb.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && udevadm trigger

# Setup cmake
mkdir build && cd build  
cmake .. -DBUILD_EXAMPLES=false -DCMAKE_BUILD_TYPE=release -DFORCE_RSUSB_BACKEND=false -DBUILD_WITH_CUDA=true -DENFORCE_METADATA=false -DBUILD_WITH_TM2=true -DBUILD_PYTHON_BINDINGS=true -DCMAKE_CUDA_ARCHITECTURES=native

# Remove old lib, clean, re-compile, and install
make -j$(($(nproc)-1))
sudo make install

```