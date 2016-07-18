1. Create a new VM
    * Name: Xinu, Type: Other, Version: Other
    * Memory: 256 MB
    * Create a virtual hard drive ­> VMDK ­> Fixed Size ­> 1GB
2. Create a serial device in the created VM
    * VM ­> Settings ­> Serial Port ­> Port1
    * Enable Serial Port
    * Port Mode: Host Pipe
    * Create Pipe (check)
    * Port/File Path: path to a pipe file (file doesn’t need to be existng, it’ll be created)
3. Create a file system on the vmdk
    * Navigate to the VM Directory and locate the Xinu­flat.vmdk file
    * Mount the file as a loop device:
```
        # sudo losetup /dev/loop0 ./Xinu­flat.vmdk
```
    * Create a DOS partition table and a primary partition on the loop device:
```
        # sudo fdisk /dev/loop0
        o create a new empty DOS partition table
        n add a new partition
```
    * Run partprobe to make sure you can now see a /dev/loop0p1 device:
```
        # sudo partprobe /dev/loop0
```
    * Format the partition with ext3 filesystem:
```
        # sudo mkfs ­t ext3 /dev/loop0p1
```
    * Mount the partition:
```
        # sudo mount /dev/loop0p1 /mnt
```
4. Installing grub on the loop device
    * Clone the git repository: git://git.savannah.gnu.org/grub.git
    * Compile grub:
```
        # ./autogen.sh 
        # ./configure
        # make
```
    * Install grub on the loop device
```
        # mkdir /mnt/boot
        # ./grub­install ­d ./grub­core ­­boot­directory=/mnt/boot /dev/loop0
```
5. Copy the xinu (elf) file in the mounted loop device
    * Download the x86 version of Xinu from: http://www.xinu.cs.purdue.edu/files/Xinu­code­x86.tar.gz and untar it
    * Compile xinu and copy it in the mounted device
```
        # sudo cp xinu /mnt
```
6. Create the file /mnt/boot/grub/grub.cfg and add the following content to it:
```
    terminal_output ­­append serial_com0 
    terminal_input ­­append serial_com0 
    multiboot (hd0,msdos1)/xinu
    boot
```
7. Unmount the loop device
```
    # sudo unmount /mnt
    # sudo losetup ­d /dev/loop0
```
8. Start minicom to listen on the created pipe
```
    # sudo minicom ­b 9600 ­D unix#<path_to_pipe_file_from_Step2e>
```
9. Start the VM from the VMWare GUI