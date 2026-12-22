# Linux kernel patch for Samsung 5120x1440@240 display

> [!CAUTION]
> USE THIS AT YOUR OWN RISK. It works for me, it might not work for you. Should you decide to proceed, I'm not responsible for anything.
> This patch might not work for all hardware.

> [!WARNING]
> I'm not a Linux kernel mantainer. I don't have any experience modifying the Linux kernel.
> I'm not the original author of this patch (see info below).
> I don't have a deep understanding of the software/hardware/firmware.
> I just found the patch and made it work for newer Linux kernels.

Some displays (e.g. my Samsung Odyssey G9 LC49G95T) don't work correctly on Linux - when trying to set the target resolution to 5120x1440 at 240Hz, the image is glitched and the display constantly turns off and on. Lowering the refresh rate fixes the issue. Everything works fine on Windows, so I'd assume there's a software issue? Chances are this bug only manifests itself on some specific hardware combinations, I didn't look into it much further.

When looking for the solution, I found a [bug report on freedesktop GitLab](https://gitlab.freedesktop.org/drm/amd/-/issues/1442) with the same issue I've been experiencing. The [comment by Harry Wentland](https://gitlab.freedesktop.org/drm/amd/-/issues/1442#note_2100617) includes a kernel patch (originally made by Robert Swiecki), which can be applied to fix this bug.

However, the patch dates back to 2023, and it can't be applied to the current kernel versions due to code mismatch. This repository provides a modified patch (`0001-drm-edid-Add-EDID-quirk-for-a-240Hz-Samsung-monitor.patch`) which will work on newer kernels.

All credit for the patch goes for Robert Swiecki and Harry Wentland. The original, unmodified patch is provided as a `original_0001-drm-edid-Add-EDID-quirk-for-a-240Hz-Samsung-monitor.patch` file, for reference purposes. It should work fine for pre-6.16 kernels IIRC.

> [!WARNING]
> I tested the current revised patch on 7.14.0-1 kernel. It might not work on other kernel versions.
> I've attached older patches which might work on some older kernels.

> [!NOTE]
> The provided link also suggests [using a custom EDID](https://gitlab.freedesktop.org/drm/amd/-/issues/1442#note_1017689), as a workaround which doesn't require compiling a patched kernel. However, while it does fix the issue, it also completely disables Freesync / Adaptive Sync for the monitor.

## Compilation and installation

Here's how to compile a custom kernel for the Manjaro Linux distribution. I don't provide instruction for other distros - sorry, you'll have to figure it out yourself. This guide is based on the [comment by Ryan Cawdor](https://gitlab.freedesktop.org/drm/amd/-/issues/1442#note_2443288).

> [!IMPORTANT]
> This is how I do it, but it might not be the optimal way. I don't claim to know anything.
> I won't provide any extra support or troubleshooting tips.
> Replace the `linux618` with the Linux kernel version you want to compile.

> [!TIP]
> The compilation process will take quite a while to complete. On my Ryzen 5700X3D CPU it takes around 20-30 minutes. You'll also need around 25-30GB of free space.
>
> On my system, the compilation speeded up after editing the `/etc/makepkg.conf` file (DO IT AT YOUR OWN RISK!) - you can use for example a CLI text editor like `nano`.
>
> Change the `MAKEFLAGS=""` line to make it say `MAKEFLAGS="-j$(nproc)"`.
> To my understanding, it makes full use of all the cores available on your CPU. Depending on your Linux distro, this change might already be in effect.

- Install the tools and dependencies necessary for compiling a Linux kernel, if you don't have them already.
    ```
    sudo pacman -S base-devel git
    sudo pacman -Syu pacman-contrib
    ```
- Download the kernel source and place it into a dedicated folder.
    ```
    mkdir ~/kernelbuild
    cd ~/kernelbuild
    git clone https://gitlab.manjaro.org/packages/core/linux618
    cd linux618
    ```
- Prepare the build for patches.
    ```
    makepkg --nobuild
    ```
- Place the `0001-drm-edid-Add-EDID-quirk-for-a-240Hz-Samsung-monitor.patch` file in the `linux618` directory.
- Edit the `PKGBUILD` file in the `linux618` directory to include your patch:
    - In the `source=( )` section, add the name of the patch (`0001-drm-edid-Add-EDID-quirk-for-a-240Hz-Samsung-monitor.patch`) at the end of the list.
    - In the `sha256sums=( )` section, add a placeholder entry (for example `'SKIP'`) at the end of the list.
- Update the patch checksums.
    ```
    updpkgsums
    ```
- Build the kernel.
    ```
    makepkg -Csf
    ```
- Install the newly compiled kernel.
    ```
    sudo pacman -U linux618-6.18.0-1-x86_64.pkg.tar.zst
    ```
- Reboot the computer. Hit `Esc` while the computer is booting to enter the GRUB. In the Advanced section, select the new kernel to boot from.

If everything goes correctly, you should now be able to run your display at 5120x1440@240 with Freesync / Adaptive Sync. Good luck!
