Why the checks are necessary:
Isoinfo is needed to extract the format of initrd from the iso. Sometimes it's called initrd.lz, sometimes other things.

Checking the grub version is to decide whether or not to add "rmmod tpm" to the grub entry (grub=>v2.04) or not (grub=<v2.02).
I tested it with grub 2.04 (Kubuntu 20.04) and it **did** boot the iso.
