TODO
- Get the UEFI grub.cfg working with a Memtest, xforcevesa, & Boot HD. (??? not sure if all those are possible ???)
- Create 'cdfs' & 'iso' options for backup mode too. (???)
- Remove e_randr files if they exist in ~/.e/  (Needs testing in all arch's to see if it's safe to do this).
- Get EFI boot & install working with 32-bit.
- Can someone confirm whether or not an ISO created by this script will boot on a Mac?
- Add support for BB builds in *buntu OS's that are booting in UEFI mode. (Builds in UEFI booted *buntu's are not currently fully supported. Their resulting ISO's have been proven to install to another UEFI system ok, but will not successfully install to a legacy/BIOS system. It fails to install the bootloader - t/s is inwork.)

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
- Confirmed working on -- Ubuntu 16.04, Ubuntu 17.04, Mint 18.1 Mate, Bodhi 4.x (If you can confirm this working on other Ubuntu based distro's, please drop me a message and let me know, I'll add it to the list!)