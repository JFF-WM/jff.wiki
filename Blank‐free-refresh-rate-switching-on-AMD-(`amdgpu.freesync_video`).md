## Why you need this

jff can match your monitor's refresh rate to the video you are watching. When a player such as mpv tells jff that the video is 24 fps (or 23.976, 25, 30 and so on), jff changes the monitor to a refresh rate that is a whole multiple of it, so every frame stays on screen for the same amount of time. That removes the judder you get from showing 24 fps on a 60 Hz screen.

How jff changes the refresh rate depends on the driver:

- **Without `freesync_video`**, jff has to switch to a different display mode. That is a full modeset, and some VRR panels take up to 5 seconds to re-sync, with the screen blank the whole time. You would see it every time a video goes fullscreen and again when it exits.
- **With `freesync_video=1`**, jff keeps the same mode and only stretches its vertical blanking, so the pixel clock and link stay the same. The amdgpu driver applies that without a full modeset, so the change is nearly instant and the screen does not go blank.

This only matters on AMD GPUs using the `amdgpu` driver, with a monitor that supports FreeSync/VRR and VRR turned on for that output in jff. On other setups jff falls back to switching modes, and the blank can happen.

## Check that your kernel supports it

```sh
modinfo amdgpu | grep -i freesync_video
```

If this prints a line, you can set the option. If it prints nothing, your kernel build doesn't have the parameter and nothing below will help.

## Enable it

There are two ways. Option A is the simplest, but it needs an initramfs rebuild, because `amdgpu` loads early during boot.

### Option A: modprobe config (works with any bootloader)

```sh
echo "options amdgpu freesync_video=1" | sudo tee /etc/modprobe.d/amdgpu-freesync-video.conf
```

Rebuild the initramfs. CachyOS uses mkinitcpio or dracut depending on how it was installed:

```sh
sudo mkinitcpio -P      # if you use mkinitcpio
sudo dracut-rebuild     # if you use dracut (CachyOS ships this helper)
```

Then reboot.

### Option B: kernel command line

Add `amdgpu.freesync_video=1` to the kernel options. Where you do that depends on your bootloader:

- **GRUB:** edit `/etc/default/grub` and append it to `GRUB_CMDLINE_LINUX_DEFAULT="..."`, then run `sudo grub-mkconfig -o /boot/grub/grub.cfg`.
- **systemd-boot:** append it to the `options` line of your entry file under `/boot/loader/entries/` (or `/efi/loader/entries/`).
- **Limine:** edit the kernel command line in `/etc/default/limine` and regenerate the entries with the tool your install uses (on CachyOS, `limine-mkinitcpio` or `limine-update`).

If you're not sure which bootloader you have, `bootctl status` and `ls /boot` will usually tell you.

Use one option or the other, not both.

## Check that it took effect

After rebooting:

```sh
cat /sys/module/amdgpu/parameters/freesync_video
```

It should print `1`.

Then make jff act on a video's frame rate: with VRR on, play a fixed-rate video fullscreen (for example a 24 fps file in mpv) and watch jff's log. When it works you will see a line like:

```
retimed 1920x1080@60.0xx
```

and the screen will not blank. If you instead see jff switch to a different mode (`monitor DP-1: mode ...@... for content at ... fps`) and the screen goes black for a moment, the parameter isn't active or the monitor isn't in VRR.