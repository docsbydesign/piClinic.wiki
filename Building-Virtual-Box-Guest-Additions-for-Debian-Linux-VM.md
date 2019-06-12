These instructions are adapted from those found at https://virtualboxes.org/doc/installing-guest-additions-on-ubuntu/

1. In the VM settings, create an IDE CD-ROM using the **VBoxGuestAdditions.iso** image.
1. Open the VM and log in with an admin account.
2. Open a terminal window and run the ```su``` command to create a super-user terminal session. From a super-user terminal session run these commands:

    1. ```apt-get update```
    2. ```apt-get upgrade```
    3. ```apt-get install build-essential module-assistant```
    4. ```m-a prepare```
    5. ```cd /media/cdrom0```
    6. ```sh VBoxLinuxAdditions.run```
    7. ```shutdown -r 0```