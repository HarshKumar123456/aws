# Create Windows server & Access it
Sabse pahle to bhai SSH wala option by default nahin rahta hai RDP (Remote Desktop Protocol) rahti hai aur iske liye RDP client ka use karna padta hai


# Use Elastic IP
Ye Basically ek aisi IP hoti hai jo change nahin hoti hai aur server ko assign kari ja sakti hai


# Mount and Unmount the EBS from both Windows and Linux 
Sabse pahle to EC2 Instances create karo Windows aur Linux dono ke liye phir kya karo ki EBS mein jakar naya volume banao aur phir use attach karo linux wale EC2 instance se aur phir use pahle linux mein mount karo with the help of these commands: 


 - List all available disks:
   
   ```
   lsblk
   
   # or
   sudo fdisk -l

   ```

 - Format the disk properly:

    ```
    sudo fdisk /dev/xvdf

    ```

 - Create a new partition table and partition:

    Inside the fdisk prompt, press ```o``` (creates an MBR partition table) or ```g``` (creates a GPT partition table). GPT is recommended.

    Press ```n``` to create a new partition.

    Press ```Enter``` to accept default values for partition number, first sector, and last sector (to use the full disk).

    Press ```w``` to save changes and exit.

    Verification: Run ```lsblk``` and confirm you now see a partition listed under the disk (e.g., /dev/xvdf1).

 - Format the new partition as NTFS:

    ```
    sudo mkfs.ntfs -f /dev/xvdf1
    lsblk -f /dev/xvdf

    ```



 - Test Mounting on linux:

    ```
    # sudo mkdir -p <Yahan par us directory ka naam likhna hai jispar volume ko mount karwana hai>
    sudo mkdir -p /mnt/shared_data

    # sudo mount -t ntfs-3g <Basically yahan par us partition ka naam likhna hai jisko mount karwava hai> <Yahan par us directory ka path likhna hai jise mount karwava hai>
    sudo mount -t ntfs-3g /dev/xvdf1 /mnt/shared_data

    # File Create karlo mast
    sudo touch /mnt/shared_data/linux_test.txt

    ```


 - Unmount from linux:

    ```
    sudo umount /mnt/shared_data

    ```

 - Windows mein mount karne ke liye kya karna hai ki pahle detach volume karo EBS wali service par jakar is particular volume ke liye magar kya hota hai ki yo jo drive haina use hamne linux mein jakar format kiya hai to kya hoga ki ye drive ```readonly``` marked hogi aur phir jaise hi ham log ```Disk Management``` mein jayenge to kya hoga ki vo wali drive online dikhegi par koi letter assign nahin hoga to powershell se ye commands chalao 
    ```
    diskpart
    list disk
    select disk x
    attributes disk clear readonly

    ```

    phir ```diskpart``` se exit karke mast apne terminal ko as administrator chalao aur commands chalao
    
    ```
    # Get-Partition -DiskNumber <Yahan Disk ka number aayega>
    Get-Partition -DiskNumber 1

    # Phir jo bhi bhi partition ko ham logon ko Drive letter assign karna hai usko select karna hai as partition 
    # Get-Partition -DiskNumber [DiskNumber] -PartitionNumber [PartitionNumber] | Set-Partition -NewDriveLetter [Yahan Drive letter aayega]
    Get-Partition -DiskNumber 1 -PartitionNumber 1 | Set-Partition -NewDriveLetter H

    ```  






# Resize and Mount and Unmount from Windows and Linux

```
sudo growpart /dev/xvdf 1
sudo ntfsresize /dev/xvdf1
sudo mount -o remount,rw /mnt/shared_data

```


### Resize and Mount and Unmount from Windows and Linux (Optional Step)
Ye wale step ki jaroorat tab padti hai jab windows ke andat se ham log operations karke phir dobara se mount karen linux ke andar to kayi baar NTFS ki bit dirty ho jati hai to Clear the NTFS Dirty Bit and Mount Read-Write:Linux Fix.Log into your Linux instance and use ntfsfix to clear the unclean journal log flag, then mount the drive normally.

```
sudo ntfsfix /dev/xvdf1
sudo mount -t ntfs-3g /dev/xvdf1 /mnt/shared_data

```




# Resize and Mount on the Linux But Root Volume
But yahan par careful hone ki jaroorat hai kyo
Sabse pahle to bhai modify karo root volume ko aur phir ye commands chalao

```
# sudo growpart <Yahan par us root volume ka naam ayega> <Yahan par us partition ka number aayega jisko resize karna chahte ho> 
sudo growpart /dev/xvdh 1

# Ye command jo hai vo file system ko bhi jo hai vo extend kar deti hai 
sudo resize2fs /dev/xvdh1

```
