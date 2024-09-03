How to use on Fedora Asahi Remix 40:

1. Enable QEMU's VNC support
    1. Install dependencies
        - Fedora 40: `sudo dnf install pixman-devel`
        - Debian 12: `sudo apt install --no-install-recommends ninja-build libglib2.0-dev flex bison libpixman-1-dev`
    1. Build QEMU again with VNC enabled
        1. Download [source code](https://www.qemu.org/)
        1. `tar xvf <downloaded .tar.xz file>`
        1. `cd <extracted directory>`
        1. `./configure --enable-vnc`
        1. `make -j8`
        1. `sudo make install`
1. Run QEMU
    1. Change the current directory to swift_os
    1. Modify `Makefile` (or instead, you can use SSH port forwarding using a SSH client app (e.g. [Blink Shell](https://docs.blink.sh/basics/tips-and-tricks#ssh-port-forwarding-from-remote-machine-to-ipad)))
        ```diff
        -       $(QEMU) -machine raspi4b -kernel $(IMG) -serial stdio
        +       $(QEMU) -machine raspi4b -kernel $(IMG) -serial stdio -display vnc=0.0.0.0:0
        ```
    1. Run `make run`
1. Connect to `<IP address>:5900` from a VNC client (e.g. [Screens](https://apps.apple.com/us/app/screens-5-vnc-remote-desktop/id1663047912) or [RealVNC Viewer](https://apps.apple.com/us/app/realvnc-viewer-remote-desktop/id352019548))