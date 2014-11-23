This page contains some frequently asked questions about the project. It is a work-in-progress.

## Motivation

### Why did you create this overlay?

Both my husband and I use Gentoo and GNOME day-to-day, and were frustrated when it started requiring systemd as a dependency (as of version 3.8). He started to put together a custom profile to use Funtoo's GNOME overlay, but, as usual, ran out of time and left it with me to complete ^-^

### Are you a 'systemd hater', then?

Hardly - my [EFI Gentoo End-to-End Install](https://wiki.gentoo.org/wiki/EFI_Gentoo_End_to_End_Install) tutorial, on the Gentoo Wiki, goes into a lot of detail about how to build up and configure a systemd/GNOME machine. But, it does seem a shame for a graphical desktop environment like GNOME to start mandating what init system you should use; hence, this project.

### Why the live-USB? Gentoo is a source-based distro, right?

Yes, I imagine many people who end up using this overlay will want to compile from source (and of course instructions are provided for how to do so). However, there's a huge overhead in emerging a large package set like GNOME, so the live-USB lets you 'road test' a complete system without having to pay that up-front cost, or risk breaking your current system. Also, if you do decide to install to your machine's hard drive permanently, copying from the live-USB is a super-quick way to do it (although not mandated, of course). And even for those going straight to a source-based install, having a running system (to check config files etc. against, in case of problems) is a useful resource.

## Installation

### Can the live-USB be used with VirtualBox?

Yes, the necessary display drivers are included as part of the image (and indeed the overlay was developed inside VirtualBox originally!) See the instructions [here](http://www.maketecheasier.com/boot-from-usb-drive-virtualbox/) (if running VirtualBox on a Windows host) or [here](http://www.metashock.de/2012/11/booting-your-usb-stick-using-virtual-box-on-a-linux-host/) (if Linux) to create a virtual machine that will boot from a USB key plugged into the host.

Note that for Linux hosts, your user (on the host) needs to be in the groups `vboxuser` and `disk` for the above to work.

## Repositories

### Can I just use `funtoo-gnome` directly, instead of your fork?

You can (just change the git URI in the `/etc/layman/overlays/funtoo-gnome-gentoo.xml` file). However, the reason I created the fork was to provide a staging ground, so that any changes in Funtoo's upstream that were incompatible with Gentoo could be masked. For example, I have omitted the `dev-libs/liblouis/liblouis-2.6.0.ebuild` from the fork, as it uses EAPI 5-progress.

I will try to sync the fork locally / rebuild / push changes at least weekly, so you shouldn't be too far off the leading edge by using it.

> You will still need `funtoo-2-gentoo` as a shim, whichever route you go.

## Other

### I like this, so shouldn't I just use Funtoo?

Quite possibly! Funtoo officially supports the OpenRC-patched version of GNOME whereas Gentoo does not (at least for now). If you are comfortable with the other small changes Funtoo imposes over Gentoo, you'll be on the mainstream track if you switch distros.

Nevertheless, there are a lot more users on Gentoo than Funtoo right now, so hopefully this overlay will help some people out (particularly, those not ready to switch to Funtoo at this point in time).

### How can I help out? Can I send a donation?

To reiterate, the authors of the actual clever stuff here are Dantrell B., Daniel Robbins, Jean-Francis Roy and Oleg Vinichenko (who put together the [`funtoo-gnome-overlay`](https://github.com/funtoo/funtoo-gnome-overlay) that this project simply leverages). If you wish to make a financial donation, therefore, the right place to send it is [Funtoo](http://www.funtoo.org/Support_Funtoo).

In a similar vein, please do feed back any patches / bug reports to Funtoo (if it touches on the main `funtoo-gnome-overlay`), or to me (if it impacts this `funtoo-2-gentoo` shim overlay).

Finally, I should point out that I'm not a Gentoo developer - but I'd love for someone in Gentoo to take this on (or rewrite it - I don't mind, as long as the end result is the same i.e., support for GNOME 3 under OpenRC). So if you can help lobby Gentoo to do that, it'd be much appreciated ^-^