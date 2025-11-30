# FatdogLinuxDeploy
A simple way to deploy Fatdog Linux

## Easy way to test drive Fatdog Linux

- created the boot partition e.g. /dev/sda2, the second partition of the harddrive. Copy the contents into the partition 
- Go to BIOS screen. Press F2 or F12 when the computer starts .
- Modify to use UEFI to boot in the bios section, and load the EFI file \EFI\boot\bootx64.efi
- copy the initird and vmlinuz to /dev/sda2 root directory by extracting the files from fatdog ISO.
- Modify the grub.conf to configure how to load different Linux kernels and adjust the parameters accordingly.
