### Preparing envirement (system) for installation.
1. Requriements: 
* Stable connection to the internet (or to **your** local mirror). 
* -- Example connection to wifi: `nmcli device wifi connect your_wifi password your_pass`
* Root rights.
* -- Example login: `sudo su`

### Prepare directory for installation.
For example, we have an installed linux and an empty USB disk for 4GB and we want to install archlinux x86_64 for BIOS systems on it.
1. Login as _root_ in your system and run `blkid` in your console.
2. Don't clear screen. Insert USB disk and run `blkid` again.
3. Compare ouputs of this commands and find your USB disk. Copy or remember it's link (It looks like `/dev/s**`). 
4. For example, it's `/dev/sdd`. Run `cfdisk -z /dev/sdd`. Make one partition (choosing `dos` type). `(new, enter, enter, write, yes, exit)`
5. Mount it. (Run `mount /dev/sdd /mnt/mnt`. Of course, replace `/dev/sdd` with **your** link and (if you want) with your dir.)

### Execute `./install_sys.sh` and answer questions.
1. Run `cd ./linux_install`. Replace `./linux_install` with **your** path.
2. Run `./install_sys.sh` and answer questions.
3. Just wait with a cup of tea.
4. Run `umount /mnt/mnt`. If you changed dir, replace it.

### Boot to installed system, login to root and execute `./pi_s2.sh`.
1. Boot to installed system on your USB disk.
2. Login as root and standart password `pass` (if you haven't changed it).
3. Run `./pi_s2.sh` and answer question.
4. Just wait with a cup of tea.
5. You are excellent. You've installed your linux on your USB disk. Enjoy using it.

### That's all. You have installed system. Good luck!
