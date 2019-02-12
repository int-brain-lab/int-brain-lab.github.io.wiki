# Spike Server

## Install Ubuntu Budgie 18.04 Long term support
Username `ibladmin` will be sudoer
Computer name (hostname) `iblserver`


## Install SSH
	sudo apt-get update
	sudo apt-get install openssh-server
	sudo service ssh start


## Install PYTHON and IBLLIB	
Installation of general Python tools  

	mkdir ~/Documents/PYTHON
	cd ~/Documents/PYTHON
	sudo apt-get install virtualenv
	sudo apt-get install git
	sudo apt-get install python3-dev build-essential
	sudo apt-get install python3-tk 

Specific install of IBLLIB

 	git clone https://github.com/int-brain-lab/ibllib.git
	cd ibllib/
	virtualenv venv --python=python3.6
	source ./venv/bin/activate
	pip install -r ./python/requirements.txt
	cd python
	pip install -e .


Mettre ça dans le bashrc:

	alias ibllib="source ~/Documents/PYTHON/ibllib/venv/bin/activate; cd ~/Documents/PYTHON/ibllib"

## Setup the RAID array through MDADM
### Server side
RAID means **Redundant Array of Independent Disks**. It is a way to group several disks together for higher access speed and/or redundancy. Here we will group 3 disks together in a RAID level 5 configuration: 2 disks of data and one for bit parity. If one disk fails, we will be able to replace the disk without losing data. This bundle of 3 disks of 4Tb will be seen by the system as a single disk of roughly 8Tb.

Install the module and identify the disks to RAID:

	sudo apt-get install mdadm
	sudo fdisk -l
	lsblk -o NAME,SIZE,FSTYPE,TYPE,MOUNTPOINT

		sda                           232.9G             disk 
		sdb                             3.7T             disk 
		sdc                             3.7T             disk 
		sdd                             3.7T             disk 

Here we will work with the 3 disks `sdb`, `sdc`, `sdd`. They should be the same size. Usually `sda` is the system disk. Make sure you identify the disks correctly as whatever is on them will be erased.


Now for array creation:

	sudo mdadm --create --verbose /dev/md0 --level=5 --raid-devices=3 /dev/sdb /dev/sdc /dev/sdd
	cat /proc/mdstat
The second command shows that the array is created and parity is being built (this takes a long time). The array is usable in the meantime so we'll continue and still be able to check on the process completion.

Now we need to format the array using a filesystem of our choice  

	sudo mkfs.ext4 -F /dev/md0

and then mount the array so it can be accessed through the folder tree.

	sudo mkdir /mnt/s0
	sudo chown -fR ibladmin /mnt/s0
	sudo chgrp -fR ibladmin /mnt/s0
	sudo mount /dev/md0 /mnt/s0

Check everything looks normal

	df -h

Should return somthing like:

	/dev/md0                             7.3T   93M  6.9T   1% /mnt/s0

Last but not least, add the array configuration and mountpoint to system files so the array is automatically assembled and mounted at each boot.

	sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf
	echo '/dev/md0 /mnt/md0 ext4 defaults,nofail,discard 0 0' | sudo tee -a /etc/fstab


## Enable SAMBA share

### On the Linux side:
	sudo nano /etc/smb.conf

And add the following lines:

	[iblserver]
	path = /dev/s0/Data
	valid users = ibladmin
	read only = no

Then restart the service and setup a specific samba password

	sudo service smbd restart
	sudo smbpasswd -a ibladmin

### On the Windows side

	net use Y: \\iblserver.champalimaud.pt\ibldata /ibladmin AndBingoWasHisName
