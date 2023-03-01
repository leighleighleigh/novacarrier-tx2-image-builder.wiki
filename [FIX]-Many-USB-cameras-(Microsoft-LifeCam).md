Some USB cameras using the `uvcvideo` driver will try and steal too much of the USB bandwidth.
The following files can be created, which changes the settings of the `uvcvideo` and `usbcore` drivers to fix this issue.

<details open>
<summary>/etc/modprobe.d/uvcvideo.conf</summary>

```
options uvcvideo nodrop=1 timeout=5000 quirks=0x80
```
</details>

<details open>
<summary>/etc/modprobe.d/usbcore.conf</summary>

```
options usbcore autosuspend=-1 usbfs_memory_mb=1000
```
</details>

Once applied, reboot the device.