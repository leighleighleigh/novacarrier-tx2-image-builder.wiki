Due to some bugs with the `uvcvideo` driver included in the `4.9.253-tegra` kernel (JetPack 32.6.1), these cameras do not function correctly out-of-the-box on the Jetson TX2. This is a known issue, and the `librealsense` repo contains scripts which patch the `uvcvideo` driver module to fix these bugs.

### Relevant Links
 - [Official Intel support page that outlines the issue](https://dev.intelrealsense.com/docs/nvidia-jetson-tx2-installation)
 - [Nova Rover LibRealSense Nuclino](https://app.nuclino.com/Nova-Rover-Team/Software/Librealsense-98c03de8-e4ba-47c4-83f0-a00614fa84b8)
 - https://github.com/IntelRealSense/realsense-ros/issues/2025
 - https://github.com/IntelRealSense/librealsense/issues/8546#issuecomment-800822718
 - https://forums.developer.nvidia.com/t/ros-realsense-d435-on-jetson-tx2-only-15fps-fhd-availlable/62420
 - https://github.com/IntelRealSense/librealsense/issues/4971

### Resolution pathways
 - Build librealsense2 in a way that avoids the required kernel patches. This boils down to using `-DFORCE_RSUSB_BACKEND=true -DBUILD_WITH_CUDA=true`, which attempts to use the userspace drivers. **We've tried this, and it doesn't seem to work.**
 - ... OR [Apply these kernel module patches](https://github.com/leighleighleigh/librealsense/blob/master/scripts/patch-realsense-ubuntu-L4T.sh) to fix the `uvcvideo` bugs, then compile `librealsense` from source.

# Build from source steps (Jetson TX2 Ubuntu 20)
These steps should ideally be performed on the Jetson TX2 itself - although it can also be done in a `chroot` environment on another machine, if needed. <br>
See [this wiki page](https://github.com/leighleighleigh/novacarrier-tx2-image-builder/wiki/%5BTIPS%5D-Use-%60chroot%60-to-modify-the-system-image) for some examples on using `chroot`.

> **A NOTE ON LIBREALSENSE KERNEL PATCHES** <br>
> To save time, **pre-built patched versions of the `uvcvideo` and `videobuf2` modules** can be found in [this librealsense fork](https://github.com/leighleighleigh/librealsense/releases/tag/v0.0.2). <br> 
> **You can use the `apply_librealsense_kernel_patches.sh` script from this repo** to apply these pre-built modules automatically.<br> Optionally, the latest kernel Image and DTB file can be replaced too.

```bash
# Apply pre-compiled kernel patches (this only works on the Nova JetPack build, v32.6.1, 4.9.253-tegra kernel)
git clone https://github.com/leighleighleigh/novacarrier-tx2-image-builder
cd novacarrier-tx2-image-builder/jetson_scripts

# Default options will NOT replace kernel and device tree files, try that first. 
# If that doesn't work after a reboot, run the script and answer 'y' to replace the kernel and DTB files.
./apply_librealsense_kernel_patches.sh

# Done! Hopefully a message regarding 'module insertion success' was printed.
```

The librealsense compilation process can then continue as normal.

```bash
# (SSH into Jetson first)

# Clone code from Leigh's fork 
git clone https://github.com/leighleighleigh/librealsense

cd librealsense 

# Apply from-source kernel patches (this requires a fair bit of storage space on the Jetson)
# NOT NEEDED IF YOU PATCHED USING NOVACARRIER REPO PATCH SCRIPT
# (This can be completed in a chroot environment too, such as during an off-jetson system image build)
# ./scripts/patch-realsense-ubuntu-L4T.sh

# Get dependencies
sudo apt-get install git libssl-dev libusb-1.0-0-dev pkg-config libgtk-3-dev
sudo apt-get install libglfw3-dev libgl1-mesa-dev libglu1-mesa-dev 

# Setup UDEV rules
sudo cp config/99-realsense-libusb.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && udevadm trigger

# Create build folder
mkdir build && cd build

# (Optional) If you need to re-compile, be sure to clean the build environment
make clean

# Run cmake to create the makefiles
cmake .. -DBUILD_EXAMPLES=false -DCMAKE_BUILD_TYPE=release -DFORCE_RSUSB_BACKEND=false -DBUILD_WITH_CUDA=true -DENFORCE_METADATA=false -DBUILD_WITH_TM2=true -DBUILD_PYTHON_BINDINGS=true -DCMAKE_CUDA_ARCHITECTURES=native

# Optionally remove the old lib
sudo make uninstall

# Move into a screen session (so the build does not crash if your SSH disconnects)
screen -S librealsensebuild

# Start the compilation. This takes about ~1 hour
make -j$(($(nproc)-1))

# Install!
sudo make install

```

You can make a wheel for pyrealsense2 after running the above compilation, like so
```
#git clone https://github.com/IntelRealSense/librealsense
cd pyrealsense2/wrappers/python
python3 find_librs_version.py /home/nvidia/librealsense/ ./pyrealsense2/
cp /usr/lib/python3/dist-packages/pyrealsense2/* ./pyrealsense2/
python3 setup.py bdist_wheel
```