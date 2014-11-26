Download a complete system live-USB image, write it to a USB key, and boot your PC with it... the quickest way to try out GNOME 3.14 under OpenRC in Gentoo!

## Prerequisites

To try this out, you will need:
* A USB key of at least 8GB capacity, with a 512-byte sector size (most standard USB keys should work).
* A PC with which to download and decompress the supplied image, and write it to the USB key. This is most easily done on a Linux machine of some sort, but tools are also available for Windows (see [here](http://tukaani.org/xz/) and [here](http://sourceforge.net/projects/win32diskimager/), for example). In the instructions below I'm going to assume you're using Linux.
* A target PC (perhaps the same machine) on which to run the image. It should have a 64-bit processor. The existing OS (if any) on the machine will be unaffected by running the live-USB.

## Downloading and Writing the Image

On your Linux box, issue:
```
# wget -c https://github.com/sakaki-/funtoo-2-gentoo/releases/download/0.95.0/genome.img.xz
# wget -c https://github.com/sakaki-/funtoo-2-gentoo/releases/download/0.95.0/genome.img.xz.asc
```
to fetch the compressed disk image file (978MiB) and its signature.

Next, if you like, verify the image using `gpg` (this step is optional):
```
# gpg --keyserver pool.sks-keyservers.net --recv-key DDE76CEA
# gpg --verify genome.img.xz.asc genome.img.xz
```

Assuming that reports 'Good signature', you can proceed.

Next, insert (into your Linux box) the USB key on which you want to install the image, and determine its device path (this will be something like `/dev/sdb`, `/dev/sdc` etc.; the actual path will depend on your system, you can use the `lsblk` tool to help you). Unmount any existing partitions of the USB key that may have automounted (using `umount`). Then issue:

> **Warning** - this will *destroy* all existing data on the target drive, so please double-check that you have the path correct!

```
# xzcat genome.img.xz > /dev/sdX && sync
```

Substitute the actual USB key device path, for example `/dev/sdc`, for `/dev/sdX` in the above command. Make sure to reference the device, **not** a partition within it (so e.g., `/dev/sdc` and not `/dev/sdc1`; `/dev/sdd` and not `/dev/sdd1` etc.)

The above `xzcat` to the USB key will take some time, due to the decompression (it takes between 15 and 30 minutes on my machine, depending on the USB key used). It should exit cleanly when done - if you get a message saying 'No space left on device', then your USB key is too small for the image, and you should try again with a larger capacity one. 

> The actual size of the uncompressed image is 15,633,408 * 512-byte sectors = 8,004,304,896 bytes.

## Booting!

Start with your target PC powered down. Insert the USB key into a free slot on the machine, and power up. As the machine starts, enter your BIOS and set the boot order so that the USB key is checked first (otherwise, whatever OS is on your machine's hard drive will come up instead!). See [these instructions](http://www.wikihow.com/Set-Your-Computer-to-Boot-from-USB-Flash-Drive#Boot_from_the_Flash_Drive_sub) for example. The key required to enter the BIOS is system-specific (try Esc, F2, F9, F12, or as prompted during boot).

> If you have a UEFI BIOS, you will need to turn compatibility ('CSM') mode on (as the image uses a conventional MBR layout) and you may also need to turn off 'ultra fast boot' (if present) since this can render USB devices invisible during early startup. Remember to revert any changes when you are done, and want to boot back into the machine's native OS again (particularly if using secure boot).

If all goes well, you should briefly see a GRUB bootloader screen, then the usual textual output as the kernel loads, mounts root and boots Gentoo. After this, the graphical GNOME login screen should appear! Click on the `demouser` tile, and type in `changeme123` (`demouser`'s initial password), and you should be running GNOME!

> You may need to move the mouse / press a key to show the login screen, if it is initially blank. Also, if you get shown the GNOME 'lock screen' instead (this has a large time and date in the centre) just press any key to clear this, and display the main login page.

> Note that, as shipped, the system uses a UK locale and keymap, so if you have problems entering the password, use the on-screen keyboard. You can easily change the keyboard settings etc. once logged into GNOME.

## Running GNOME

Once logged in, have fun and explore GNOME! The root password is also `changeme123`. If you need a wireless network connection, click on the top-right 'power' icon and follow the prompts under "Wi-Fi". You can see all the installed applications by moving your mouse quickly into the top left "Activities" corner, and clicking on the 'nine squares' tile in the dock that then appears on the left.

> The kernel configuration used for the image is based on that from the Gentoo 'minimal install iso', with additional graphics drivers enabled (and a few other small changes). In particular, to keep the image a reasonable size, not all possible Wi-Fi drivers are present, so you may find that Wi-Fi support is absent on your machine (a situation easily rectified, should you wish to install GNOME permanently, using `genkernel --menuconfig all`).

Any changes you make will be saved to the USB, so they'll be there next time you boot from the USB key. The image has a full Portage tree installed, so you can `emerge` packages if you like (be sure to set an appropriate mirror if you plan to do much of this).

Of course, to revert back to the standard OS on your machine, simply power down, remove the USB key, and power up again.

## Next Steps

If you like this GNOME 3.14 / OpenRC / Gentoo system, and want to install it permanently on your PC's hard drive, you can do so easily (it takes less than 15 minutes, when booted from the USB image, as you are currently). Full instructions are provided [[here|Installing from the Live-USB to an MBR Drive]] (for a conventional, MBR setup) and [[here|Installing from the Live-USB to a GPT Drive]] (for UEFI/GPT). (Note, this is strictly optional, you can always continue to run GNOME / Gentoo from the USB key, if you are just experimenting.)

> If you'd rather install from source, see [[these instructions|Setting Up the Overlays, and Emerging GNOME from Scratch]] instead.

## Miscellaneous Points

* If you have a USB key larger than the minimum 8GB, after writing the image you can easily extend the size of the third (root) partition (using `fdisk` and `resize2fs`), so you have more space to work in. See [these instructions](http://geekpeek.net/resize-filesystem-fdisk-resize2fs/), for example.
* To play MP4 videos in GNOME (in `Totem` and `Web`), you'll need to install the `gst-plugins-libav` package (`emerge --ask --verbose media-plugins/gst-plugins-libav`, as root).

