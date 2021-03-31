Most of the manuals are written to cover all the use cases For example nixOS manual covers installation on legacy boot and uEFI system. It also adds instructions for Mac. Nothing wrong with it but it means a reader needs to meander  her way through a lot.  Manuals also try to give too much information. Atleast as much as the manual writer knows. Again a problem for the new users. This page is an attempt to simplify the installation manual for most intended users of this configuration ie old hardware that is anyway slowing down on Graphical user interface. 

# Installation (20.09)

## What to install  (10 minutes - based on your network speed)
- Assuming it is already a Linux machine, run `lscpu` where you want to install the nixOS. . If you current windows user, you are probably on a 64 bits machine but I am sure there should be a way to find it out in Windows. 
- Look for CPU op-mode(s); if it is "32 bit and 64 bit", you should go for 64 bit minimal iso . If it is "32 bit only" than you got to contend with 32 bits minimal. Just a caution here - installation on 32 bits systems can run for days. PLease see the note below. 
- Download the iso version you feel right for your system. I am going with 64 bit minimal install of nixOS 20.09 from nixos.org and burn cdrom. Its around 550 mb so it will fit nicely on a single 700 mb cdrom though these days most people use usbs.

## Boot with CD ( 5 Minutes - we need to reboot)
- Set the BIOS set up to boot up from the CDROM. Machines have different ways to get into the BIOS set up. Just google for your laptop make model. Once inside the BIOS setup , look for Boot tab and fix the boot up sequence.
- Insert the CD and reboot.
- Since machine is supposed to first look for the CD images for boot, it will find the nixos CD and boot the iso image. This is pretty much live CD. It has two user ids - root and nixos. Both are without password. The log in is in nixos. Since root has no password , you can sudo without need to key in password. If you want to do the installation through ssh then you will need to create a password for nixos and generate an ssh key. If you are installing on a 32 bit system, its a good idea to do it with ssh because the installation can take days. 

- The minimal install comes only with nano editor. That's is fine cuz there is not much of editing here during install except for a minor tweak in the last step. If you want , you can install editor of choice with `nix-env -iA nixos.vim`

## Partition the disk, generate configuration and install (45 mins)
- nixOS doesn't come with a graphical partitioning tool. But it ships with many tools such as parted , fdisk, cfdisk and gdisk etc. My machine is BIOS based (no uEFI) and I have a 500 Gigs scsi hard disk.
- You can start nixos manual with nixos-help command in the current log in (ie nixos) and just press `ctrl+altr+f2` to get to tty2. You can come back to help manual anytime by pressing `ctrl+ALtr+f1`. Manual is little hard to comprehend first time because it covers many scenarios. If your system is a BIOS based (aka legacy MBR and you don't need GPT) then this page should be easier to follow. 
-  Run following commands as root (or with sudo) to use `parted` to partition the disk
    - `parted /dev/sda -- mklabel msdos`  #This means you are setting up a new partition table. Which means everything on the disk (sda - assuming you have only one disk. If you have two disks, second is called sdb- probably your usb is showing as sdb at this stage. Check with lsblk) will be wiped off.
    - `parted /dev/sda -- mkpart  primary 512MiB -16GiB` #This means parted will spread the root disk everywhere except for the  first 512 mb and last 16 gigs that we will used for boot and for swap respectively. 
    - `parted /dev/sda -- mkpart primary linux-swap 16GiB 100% ` #This means that the last 16 Gigs are dedicated to swap. 16 Gigs of swap space is more than enough if you have 8 gigs of RAM. You can do with 8 gigs of swap if your RAM is 4 Gigs. 
    - ` mkfs.ext4 -L nixos /dev/sda1` #You labeled your root partition `nixos`. This will help in mounting it later. Note that mkfs is not a parted sub command. It is used to format the disks to ext3 or ext4. Default is ext2. At the same time it can label the volume. Labeling helps; otherwise you will need to install by uuid which is little bit of pain to find. 
    - `mkswap -L swap /dev/sda2`  #you labeled swap partition `swap` and also formatted it to use it as swap during installation process because install is pretty memory intensive . 
    - `swapon /dev/sda2`  #you asked to use the swap partition on sda as a swap space even during installation process. This is good because install is pretty memory intensive. 
   - `mount /dev/disk/by-label/nixos  /mnt`  #you mounted the root partition of disk to /mnt of cdrom. 
   - `nixos-generate-config --root /mnt`  #You asked nixos on CD to create a standard config file that includes the autodetected hardware of your system. You can see the `hardware-configuration`file embedded in this configuration but don't change it. You also need to edit this configuration.nix (using nano) to let the system know where to put the boot. So basically `nano configuration.nix` and uncomment the line that says `boot.loader.grub.device = "/dev/sda"`. This means that the nixos will put your grub (boot) file at the beginning of your hard disk before the root partition. 
   - If you survived this far; run `nixos-install`.
   - If everything went well, and you have good wired internet , it should take around 15-30 minutes to get the base system up and running. NixOS will offer you to change the root password if installation went through well.  
   - If you survived this far; run `nixos-install`.
   - If everything went well, and you have good wired internet , it should take around 15-30 minutes to get the base system up and running. NixOS will offer you to change the root password if installation went through well
   - You may change the password of user `nixos` as well with `sudo passwd nixos` or else you will need to login as root when you reboot the system. 

## Change the configuration 

The next obvious step after reboot is to change the configuration file. You can use the `Vowel` or there are tons of configs on githubs. I will recoomend reading through `man configuration.nix` before making major changes to your system configuration. 

# NOTE - on my 32 bit 2006 Dell Inspiron 6000 , it took more than 24 hours to install vowel packages over the minimal install. On 64 bit dektop from 2009 , it took just 30 mins. The reason, as appears to me is nix doesn't cache the 32 binaries cuz hardly anyone uses them. Eventually you end up downloading the source code and making the binaries on your old machine - another way to die (:-)
