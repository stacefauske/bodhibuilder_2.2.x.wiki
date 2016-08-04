TODO
- Get the UEFI grub.cfg working with a Memtest, xforcevesa, & Boot HD. (??? not sure if all those are possible ???)
- Create 'cdfs' & 'iso' options for backup mode too. (???)
- Remove e_randr files if they exist in ~/.e/  (Needs testing in all arch's to see if it's safe to do this).
- Get EFI boot & install working with 32-bit.
- Can someone confirm whether or not an ISO created by this script will boot on a Mac?
- Determine whether to use sudo or gksudo in the ubiquity icon based on something. (Like maybe the desktop? Not sure at the moment. But in testing, Enlightenment has required sudo, while Mate and Lxde have required gksudo. If gksudo is used in enlightenment, it prompts for a password. But if sudo is used in Mate or Lxde, the installer won't even run from the icon.)
- Add support for builds in OS's that are booting in UEFI mode. (Builds in UEFI booted buntu's are not currently supported. Their resulting ISO's have been proven to install to another UEFI system ok, but will not successfully install to a legacy/BIOS system.)

DONE
- Add support for other display managers other than LightDM
- Create a (sudo) ubiquity.desktop file and icon to replace the stock file on the desktop
- Add a 'df -h' at the beginning of the script so we can see what disk space the user has started with
- Change the "dist only" options to be available in backup mode too
  (I'm thinking the language and custom grub options will be helpful in backup mode too)
- Boot to HD working in isolinux for VirtualBox.
- Added file /etc/bodhibuilder/apt/custom_repos for custom repo's.
  Add custom repositories and the comments for them to this file, and during firstboot
  of the newly installed OS, this entire file will be appended to /etc/apt/sources.list.
- Added line "GRUB_GFXPAYLOAD_LINUX=auto" to file /etc/bodhibuilder/grub/grub.bodhi.
- Remove bodhibuilder from menu in live cd.
- Prompt to change an edited conf file on bodhibuilder install.
- Use xorriso to create all ISOs. No more genisoimage for ISO creation. 