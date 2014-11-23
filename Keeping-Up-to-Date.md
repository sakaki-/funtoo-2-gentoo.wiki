Keep your installed system up-to-date, overlays and all!

## Update Procedure (using `eix`)

If you have followed the installation instructions on this wiki, you will currently have a correctly configured copy of `eix`.

You can then do the following to synchronize your Portage tree, overlays, and data cache:

```
# eix-sync
```

Once that completes, you can issue:
```
# emerge --ask --verbose --deep --with-bdeps=y --newuse --update @world
```
to update your system.

> Although you _can_ perform an `@world` update when running from the live-USB, it is best not to, since there is only limited free space on the image (unless you have a larger USB key, and have resized the root filesystem).

## Other Points

If you are using this overlay, be sure to check this wiki and the [Funtoo bug reporting system](https://bugs.funtoo.org/secure/Dashboard.jspa) if you experience non-obvious build errors - it is possible that changes in the `gentoo-gnome` overlay in the future may require you to install additional packages.