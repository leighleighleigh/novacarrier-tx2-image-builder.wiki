Consult the version table [here.](https://github.com/pytorch/vision)
```bash
git clone https://github.com/pytorch/vision
cd vision
# Our version of pytorch (v1.10) requires a certain version of torchvision
git checkout v0.11.1
# Install (--user means it will install to `~/.local/lib/python3.8/...`)
python3 setup.py install --user

# To make a wheel file
python3 setup.py bdist_wheel 
# File will be in ./dist/
```
Here is a pre-compiled wheel: [torchvision-0.11.0a0+fa347eb-cp38-cp38-linux_aarch64.whl](torchvision-0.11.0a0+fa347eb-cp38-cp38-linux_aarch64.whl)