Install a GNOME 3.14 system (with OpenRC) from source, onto an existing Gentoo system!

## Installation Procedure

I'm going to assume that, having followed the vanilla [Gentoo handbook process](https://www.gentoo.org/doc/en/handbook/handbook-amd64.xml?part=1), you are currently running a stock amd64 Gentoo system, and would now like to use GNOME 3.14 under OpenRC.
> Note - `amd64` covers Intel-based x86_64 systems too, the reference to AMD is an historical artefact.

### Process Outline

The overall process is as follows:

1. Set up the `layman` tool, and install the two necessary overlays using it;
2. Select our new, custom profile;
3. Modify your Portage configuration;
4. Perform an `@world` update;
5. `emerge` GNOME!
6. Ensure you have the necessary kernel settings;
7. Configure GNOME startup;
8. Reboot and enjoy!

Let's go!

### Step 1: Set up layman, and Install the Overlays 

If you haven't already installed **layman**(8) (Gentoo's overlay tool), do so first (as root):
```
# emerge --ask --verbose app-portage/layman
# echo 'source "/var/lib/layman/make.conf"' >> /etc/portage/make.conf
```

Next, you need to set up two custom layman entries, for the `funtoo-gnome-overlay` and `funtoo-2-gentoo` overlays. Issue:
```
# nano -w /etc/layman/overlays/funtoo-gnome-gentoo.xml
```
And put the following text in the file:
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE repositories SYSTEM "/dtd/repositories.dtd">
<repositories xmlns="" version="1.0">
        <repo priority="60" quality="experimental" status="unofficial">
                <name>funtoo-gnome-gentoo</name>
                <description>Funtoo's Gnome overlay (by Dantrell B. et al) remapped for Gentoo.</description>
                <owner> 
                        <email>sakaki@deciban.com</email>
                        <name>sakaki</name>
                </owner>
                <source type="git">https://github.com/sakaki-/funtoo-gnome-overlay.git</source>
        </repo>
</repositories>
```
Save, and exit `nano`. Then, issue:
```
# nano -w /etc/layman/overlays/funtoo-2-gentoo.xml
```
and put the following text in that file:
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE repositories SYSTEM "/dtd/repositories.dtd">
<repositories xmlns="" version="1.0">
        <repo priority="70" quality="experimental" status="unofficial">
                <name>funtoo-2-gentoo</name>
                <description>Allow use of Funtoo's Gnome overlay in Gentoo.</description>
                <owner> 
                        <email>sakaki@deciban.com</email>
                        <name>sakaki</name>
                </owner>
                <source type="git">https://github.com/sakaki-/funtoo-2-gentoo.git</source>
        </repo>
</repositories>
```
Save, and exit `nano`. Then run the following, so `layman` picks up the new overlays, and starts using them:
```
# layman --sync-all
# layman --add="funtoo-gnome-gentoo"
# layman --add="funtoo-2-gentoo"
```
### 

## Step 2: Select the New Custom Profile

The `funtoo-2-gentoo` overlay makes a new, custom profile available for your use. This profile provides the files `make.defaults`, `package.mask`, `package.unmask`, `package.use` and `use.mask`, containing a compendium of settings copied over from Funtoo (which itself uses a different, more modular profile system than Gentoo).

> These notes have been tested using a 'base' `default/linux/amd64/13.0` installation as a starting point. As such, if you are attempting to come across from e.g., an existing `systemd` profile, you may experience some issues not mentioned here. (Of course, if you *have* managed to perform a 'crossgrade' of this type, please feel free to post information about it on this wiki, to help out others who may want to do a similar thing.)

Begin by listing your currently available profiles. Issue:
```
# eselect profile list
  [1]   default/linux/amd64/13.0 *
  [2]   default/linux/amd64/13.0/selinux
  [3]   default/linux/amd64/13.0/desktop
  [4]   default/linux/amd64/13.0/desktop/gnome
  [5]   default/linux/amd64/13.0/desktop/gnome/systemd
... additional output suppressed ...
  [20]  hardened/linux/uclibc/amd64
  [21]  funtoo-2-gentoo:default/linux/amd64/13.0/desktop/gnome/funtoo

```
The output line with the asterisk denotes your currently selected profile. Note the new `default/linux/amd64/13.0/desktop/gnome/funtoo` profile available as item 21 in the above (the numbering on your system may differ). Select that profile now; issue:
```
# eselect profile set 21
```
> If the custom profile was listed under a different index number on your system, substitute that for `21` in the above.

Check the new profile is now set correctly:
```
# eselect profile show
Current /etc/portage/make.profile symlink:
  funtoo-2-gentoo:default/linux/amd64/13.0/desktop/gnome/funtoo
```
As its name suggests, in addition to supplying custom information related to the use of the Funtoo overlay, this profile also inherits settings (transitively) from the existing `default/linux/amd64/13.0/desktop/gnome` profile.

### Step 3: Modify your Portage Configuration

Next, there are a few changes you will need to make to your Portage configuration files, before you are able to `emerge` GNOME.

First, (assuming you have `ACCEPT_LICENSE="-* @FREE"` set in `/etc/portage/make.conf`) you need to permit a few additional licenses; these are benign. Issue:
```
# nano -w /etc/portage/package.license
```
and append the following lines to the file:
```
# required by GNOME 3.14 (Funtoo)
>=x11-themes/adwaita-icon-theme-3.12.0 CC-Sampling-Plus-1.0
>=gnome-base/gdm-3.14.1 CC-Sampling-Plus-1.0
>=x11-themes/gnome-icon-theme-3.12.0 CC-Sampling-Plus-1.0
```
save and exit `nano`.

Next, you will need to make some changes to your `/etc/portage/make.conf` file. Issue
```
# nano -w /etc/portage/make.conf
```
if you are not currently on the 'testing' branch (`~amd64`), you _need_ to set this now. Ensure you have the following lines in the file:
```
# Use the 'testing' branch
ACCEPT_KEYWORDS="~amd64"
```
Next, modify (or add if not present) the lines setting the `VIDEO_CARDS` and `INPUT_DEVICES` variables, to suit your system. For example, if your machine is a typical Ultrabook laptop (with integrated Intel HD graphics), you could specify (still in `/etc/portage/make.conf`):
```
VIDEO_CARDS="intel i915 i965"
INPUT_DEVICES="evdev synaptics"
```
whereas if it is a desktop machine with an NVIDIA card (and you wanted to use open-source drivers), you could instead use:
```
VIDEO_CARDS="nouveau"
INPUT_DEVICES="evdev"
```
Once you have made the edit, save and exit `nano`.

> Note: given that the GNOME `emerge` is very lengthy, you might want to consider setting up parallel building before continuing. See [this article](https://www.preney.ca/paul/archives/341) for some good pointers.

Next, ensure that you have an `/etc/portage/repos.conf` file. If you do not, follow the instructions [here](https://wiki.gentoo.org/wiki/EFI_Gentoo_End_to_End_Install/Building_the_Gentoo_Base_System_Minus_Kernel#Final_Preparations_for_the_chroot) to set it up. The contents of the file should look as follows (with an appropriate `sync-uri` for your location, obviously):
```
[DEFAULT]
main-repo = gentoo

[gentoo]
location = /usr/portage
sync-type = rsync

sync-uri = rsync://rsync.uk.gentoo.org/gentoo-portage
```

Finally, check you have a UTF-8 locale selected:
```
# eselect locale list
Available targets for the LANG variable:
  [1]   C
  [2]   POSIX
  [3]   en_GB
  [4]   en_GB.iso88591
  [5]   en_GB.utf8 *
  [ ]   (free form)
```
(your output may well vary from the above, which shows a valid setup for a UK machine).

If you do not have a UTF-8 locale selected, follow [these Handbook instructions](https://www.gentoo.org/doc/en/handbook/handbook-amd64.xml?part=1&chap=6#doc_chap5) to create (if necessary) and set one now.

### Step 4: Perform an `@world` Update

Now, before going any further, it is **very important** to update your software, since the profile change (and migration to `~amd64`, if you were previously using `amd64`) will have introduced significant USE flag changes, modifications to the `@system` set, etc.

> Important: do not skip this step; if you do, the GNOME `emerge` in step 5 will probably fail.

Issue:
```
# emerge --sync
# emerge --verbose --deep --with-bdeps=y --newuse --update --pretend @world && echo 'Good to go!'
```
Assuming that displays `Good to go!`, issue:
```
# for ((i=0;i<5;i++)); do emerge --verbose --deep --with-bdeps=y --newuse --update @world && echo 'All done!' && break; done
```
This may take some time to complete! If you get the message `All done!`, the update has finished successfully.

> Note: because this is such a large `emerge`, it is possible that you will encounter some problems, particularly if using build parallelism, which can be solved with a re-try. That's why, although slightly inelegant, I have put the `emerge` above in a `bash` `for` loop. Feel free to modify if desired.

Finally, deal with any configuration-file clashes:
```
# dispatch-conf
```

### Step 5: `emerge` GNOME!

OK, you are now ready to `emerge` GNOME! For safety, since the following may result in a lost network connection (due to `/etc/resolv.conf` getting overwritten), begin by saving a copy of this file for future reference:
```
# cp /etc/resolv.conf /root/resolv.conf
```
Next, download all the tarballs needed by the build. Issue:
```
# emerge --verbose --noreplace --keep-going --pretend  gnome-base/gnome && echo 'Good to go!'
```
assuming that reports `Good to go!`, issue:
```
# for ((i=0;i<5;i++)); do emerge --verbose --fetchonly gnome-base/gnome && echo 'All done!' && break; done
```
this may take quite some time to complete, depending on your network connection.

> This will fetch a lot of packages, and it isn't unheard of (particularly on a slow connection) for a few to fail to load, an issue that can be solved with a re-try. Therefore, although a little inelegant, I have used a `bash` `for` loop in the above. Feel free to modify if desired.

Once it has finished (you get the message `All done!`), you are ready to actually do the `emerge`. Issue:
```
# for ((i=0;i<5;i++)); do emerge --verbose --noreplace --keep-going gnome-base/gnome && echo 'All done!' && break; done
```
This will take a **long** time to run, on the order of half a day, even on modern machines. If you see the message `All done!`, it has completed successfully.

> Note: because this is such a large `emerge`, it is possible that you will encounter some problems, particularly if using build parallelism, which can be solved with a re-try. That's why, although slightly inelegant, I have put the `emerge` above in a `bash` `for` loop. Feel free to modify if desired.

> If you still have problems, and you **are** using build parallelism, you could try temporarily inhibiting this, using `MAKEOPTS="" EMERGE_DEFAULT_OPTS="" emerge --ask --verbose --keep-going gnome-base/gnome` instead (some packages have problems with parallel make, and it is also possible to run out of memory, causing a lot of swapping). However, for most machines, the standard invocation above should work.

Deal with any configuration file clashes:
```
# dispatch-conf
```

Finally, if your `/etc/resolv.conf` has been cleared during the install, reset it:
```
# cat /root/resolv.conf > /etc/resolv.conf
```

### Step 6: Ensure Your Kernel Settings are Correct

Next, you will need to ensure your kernel has the necessary drivers and options to support the graphics hardware used on your system. If your current kernel already has this set up correctly, on boot-up you'll most likely see the console switch to a nice 'high-resolution' version, prior to being offered the initial (textual) login prompt. If you see this, skip directly to step 7 now.

However, if you _don't_ (and are currently working on fallback 'low-res' console mode on your machine), you almost certainly need to modify your kernel configuration. GNOME will not start up unless you address this.

Fortunately,  if you built your initial kernel using the `genkernel` tool, per [these Gentoo Handbook instructions](https://www.gentoo.org/doc/en/handbook/handbook-amd64.xml?part=1&chap=7#doc_chap3), the process is very easy. Simply issue:

```
# genkernel --menuconfig --no-clean all
```
Eventually, this will bring you to the kernel build system's `menuconfig` interface, where you can select relevant kernel options. The most important ones (for our current purposes) are those under `Device Drivers -> Graphics support -> Direct Rendering Manager` (CONFIG_DRM). Make sure you select or modularize everything relevant to your hardware. For example, on an Ultrabook with integrated Intel graphics, you would need to choose as follows:

![Selecting Intel graphics options in menuconfig](https://raw.githubusercontent.com/sakaki-/resources/master/funtoo-2-gentoo/images/Setting_intel_graphics.png)

As above, be sure to select any 'modesetting' options, if available.

> Obviously, choose settings appropriate for your particular hardware.

> Incidentally, if you are running with `ACCEPT_LICENSE="-* @FREE"` set in `/etc/portage/make.conf`, you'll need to ensure the following are in your `/etc/portage/package.license`:
```
sys-kernel/gentoo-sources freedist
sys-kernel/linux-firmware freedist
```

It is also recommended to have up-to-date firmware on your system (so that Wi-Fi, Bluetooth etc. will work properly); to `emerge` this, issue:
```
# emerge --ask --verbose --noreplace sys-kernel/linux-firmware
```

Reboot once done, and make sure you now see the switch to a high-res textual display during boot.

> If you are familiar with kernel configuration, you can of course use your preferred workflow here, in place of `genkernel`. The important thing is to ensure that your system is running a kernel with the appropriate drivers available (at least as modules), prior to attempting to run GNOME for the first time.

### Step 7: Configure GNOME Startup

If you have reached this point, congratulations, you are ready to try out GNOME 3.14 under OpenRC!

I'm going to assume that you have (in accordance with [Chapter 11](https://www.gentoo.org/doc/en/handbook/handbook-amd64.xml?part=1&chap=11) of the Gentoo Handbook) created at least one 'regular' user on your system. I'll use "sakaki" as that user's name in the below, obviously, substitute your own regular username.

First, start Bluetooth and printing services, and ensure that they come up on boot too. Issue:
```
# rc-update add bluetooth default
# rc-update add cupsd default
# rc
```

Next, if you are runing `dhcpcd`, per [these notes](https://wiki.gentoo.org/wiki/NetworkManager#OpenRC) it is strongly recommended that you remove it, since it clashes with NetworkManager in certain situations. To do this, issue:
```
# rc-update del dhcpcd default
# /etc/init.d/dhcpcd stop
# emerge --ask --verbose --depclean net-misc/dhcpcd
```
and also, remove any other managed connections:
```
# for service in $(rc-update show default | grep 'net\.' | awk '{ print $1 }'); do rc-update del $service default; done
```

Lastly, due to some start-up dependencies, we need to make sure that `net.lo` provides the `net` service. Issue:
```
# echo 'rc_provide="net"' >> /etc/conf.d/net.lo
```

Right, now we can start NetworkManager, and make sure it comes up on boot too. Issue:
```
# rc-update add NetworkManager default
# rc
```

Ensure your regular user is in the appropriate groups:
```
# usermod -a -G lp,audio,video,cdrom,usb,users,portage,wheel sakaki
```

> If running under VirtualBox, you should also add your user to the `vboxguest` and `vboxsf` groups.

Next, become your regular user, and then set their `~/.xinitrc` file appropriately (this is only necessary for this test run):
```
# su - sakaki
sakaki> nano -w ~/.xinitrc
```
and edit that file so it reads:
```
export XDG_MENU_PREFIX=gnome-
exec ck-launch-session gnome-session
```
Save and exit `nano`.

Now you can try running GNOME manually. Still as the regular user, issue:
```
sakaki> startx
```

And hopefully you should be dropped into a GNOME session, logged in as your regular user (you may need to move the mouse to unblank the screen)!

If that works, simply log out of the GNOME session (click on the menu in the top right of the screen, then click on your user name to reveal the option), and you should be dropped back to your regular user's text prompt (with a lot of X11 output!).

Come back out to be `root` and set the GNOME display manager, `gdm`, up to run on boot, so you will have a graphical login automatically. Issue:
```
sakaki> exit
# nano -w /etc/conf.d/xdm
```
and edit the line that defines the `DISPLAYMANGER` variable, so that it reads:
```
DISPLAYMANAGER="gdm"
```
Save and exit `nano`.

> Note that this should have been set _automatically_ for you by the install, but it is best to check. 

Then issue:
```
# rc-update add xdm default
```
to ensure that the display manager starts at boot.

### Step 8: Reboot and Enjoy!

Lastly, issue:
```
# reboot
```
When your machine comes back up, you should be prompted with a GNOME graphical login screen (if you get a blank screen, be sure to try moving the mouse / pressing some keys). Have fun ^-^

> If you have any issues with the password entry on login, it may be due to incorrect keyboard settings in GNOME, which you haven't configured yet. Use the 'man in a circle' icon to bring up an on-screen keyboard, and enter the password for your first login using that. Once successfully logged in, you can easily [adjust the keyboard settings](https://wiki.gentoo.org/wiki/EFI_Gentoo_End_to_End_Install/Setting_up_the_GNOME_3_Desktop#GNOME_Keyboard_Settings) within GNOME itself.

## Next Steps

I recommend you install the `eix` tool. This not only makes it simple to review packages' USE flags, versions etc., it also enables you to synchronize your main Portage tree, and any installed overlays, with a single operation.

To install `eix`, issue:
```
# emerge --ask --verbose app-portage/eix
```

Next, issue:
```
# nano -w /etc/eix-sync.conf
```
and place the following text in that file:
```
# Per https://wiki.gentoo.org/wiki/Overlay#eix_integration
# Sync all overlays
*
  
# Regenerate overlay metadata
@emerge --regen || true
```
save and exit `nano`. 

Next issue:
```
# nano -w /etc/eixrc/01-cache
```
and put the following text in that file:
```
# Per https://wiki.gentoo.org/wiki/Overlay#eix_integration
OVERLAY_CACHE_METHOD="assign"
```

Finally, to ensure `eix` produces sane colour output on a GNOME terminal, issue:
```
# echo 'SOLARIZED=true' > /etc/eixrc/99-colour
```

Next, see [[these notes|Keeping-Up-to-Date]] about using `eix` to keep your system up to date.
