## EBS ne Multi Attach bhi kar sakte hain

Multi Attach EBS ke liye kya hota hai ki simply kuchh EBS types hamein multi attach ka option provide karate hain aur inke liye hamein kya karna hota hai ki file system vo wala choose karna hota hai jo cluster aware hota hai taaki multi attach karne se multi access karte vakt koi issue na aaye.

Multi Attach karne se kya hota hai ki bhai I/O fencing ka support nahin rahta hai aur ye I/O fencing protocols jo hai vo control kare se write access in a shared storage environment to maintain data consistency samjhe.

Aur ye Multi Attach Volumes jo hain vo boot volumes nahin ho sakte hain 



## EBS Snapshot bhi bana sakte hain

Sabse pahle to kya karo ki mast apna EBS create karo aur ham log windows aur linux donon mein hi Snapshot banakar use karne wale hain to mast common file system use karlo. EBS create karke attach karlo apne linux instance mein samjhe.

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

Ab dekho simply kya karna hai ki Create Snapshot wale option par jao aur snapshot bana lo us volume ka aur ye detach karna yaa umount karna bhi important nahin hai Snapshot create karne ke liye samjhe. Phir jab snapshot ban jaye to simply kya karna hai ki us wale snapshot se ek volume create kar sakte hain aur can mount it to supported on the OS with the file system present in it ab kyonki hamne ntfs mein format kiya tha to ham mount kar sakte either windows or linux samjhe.




## EBS snapshots creations ko automate kar sakte hain

Ab dekho hamare usecase mein kya ho sakta hai ki hamein kuchh particular time par snapshots lekar rakhne hain to ham kya kar sakte hain ki policies set kar sakte hain ki har din backup lena hai kitni baar backup lena hai har ghante yaa kuchh aur samjhe.




# Recycle Bin

Recycle bin ki help se Snapshots, Volumes yaa machine image ko ham log deletion ke baad bhi rakh sakte hain kuchh particular time ke liye. Iske liye we have to simply set a retention rule jo batayega kya rakhna hai kya nahin samjhe.




# EBS Encryption ko By default enable bhi kar sakte hain



## EBS Snapshots ko ham log copy karke mast region change kar sakte hain phir naye region mein volume create kar sakte hain us copied snapshot se samjhe.